# Lab 02 — Tombstone Record, Deletion Walk, and Idempotent Re-Ingest Guard

**Duration:** ~75 minutes · **Primary chapter:** 05 (secondary: 03, 06) · **Output:** a runnable Python module + a committed pytest suite + a SQLite-backed provenance/tombstone store

## Objective

Chapter 05 is explicit that a takedown is not "delete the chunks". It is a walk across the derivative graph — provenance record → chunks → vault records → log references → caches → backup replay — anchored on an **immutable tombstone record** keyed on `(source_system, source_id, checksum_sha256)`. The tombstone is the artefact that makes the operation auditable ("did we delete D?" has a documented answer), idempotent on re-ingest, and recoverable across backup restores.

This lab builds the two durable parts — the provenance store and the tombstone store — plus the two operational parts — the deletion walk and the re-ingest guard — and proves three invariants chapter 05 names:

1. **Idempotent re-ingest on identical bytes.** A fresh fetch of a tombstoned content hash short-circuits in `ingest()` with a `blocked_by_tombstone` status, no chunks are written, and the attempt is audit-logged.
2. **New versions of the same source are not globally blocked.** A fetch of the same URL whose bytes have changed (new `checksum_sha256`) is admitted — the tombstone is a per-version block, not a URL-level ban. Chapter 05 calls this out explicitly ("both patterns exist; pick the one that fits the use case" — this lab picks per-version because that is the chapter's worked example).
3. **The deletion walk is ordered and recoverable.** The tombstone is written **first** so the operation is recoverable on partial failure; chunks and vault records are deleted after; the attempt is logged throughout.

This lab is **not** a replacement for any exercise — no exercise in mod-109 builds the ingest-side provenance / tombstone machinery directly. It is the smallest runnable artefact that proves you understood chapter 05's ingest-side controls well enough to defend them in the chapter-06 system card's section 7.5 ("Tombstoning").

## Prerequisites

- Chapter 05 read; chapters 03 (for the vault-stub shape) and 06 (for the system-card-slice framing) open for reference.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` installed:

  ```bash
  pip install "pytest>=7.0"
  ```

  SQLite ships with Python's standard library — no extra install. The lab deliberately avoids pgvector / a real vector store so it stays dependency-light; the ingest-side logic is agnostic to the underlying store, and swapping the stubbed `ChunkStore` for a real pgvector table is a mechanical substitution the lab's test shape anticipates.

- A scratch folder — this lab writes ~260 lines plus a small SQLite file.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-tombstone && cd lab02-tombstone
touch tombstone.py test_tombstone.py
```

**Expected:** `ls` prints `tombstone.py`, `test_tombstone.py`.

## Step 2 — Write the provenance store, tombstone store, and deletion walk

Open `tombstone.py`. The file has six sections: the `DocumentProvenance` and `Tombstone` records; a SQLite-backed `ProvenanceStore`; an in-memory `ChunkStore` + `VaultStub` + `AuditLog`; the `ingest()` function with the tombstone guard; the `tombstone_and_delete()` deletion walk; and a small CLI for a manual smoke run. Paste:

```python
"""Document provenance, tombstone record, and the deletion walk — chapter 05.

Three invariants the chapter 05 'Tombstoning' section prescribes and this
module enforces:

  1. Idempotent re-ingest on identical bytes. `ingest()` short-circuits on a
     `(source_system, source_id, checksum_sha256)` match in the tombstone
     store, writes no chunks, and audit-logs the attempt.

  2. Per-version block, not URL-level ban. A new fetch of the same URL
     whose bytes have changed is admitted, because the checksum does not
     match any tombstone.

  3. Ordered deletion walk. The tombstone is persisted *first* so the
     overall operation is recoverable after a partial failure; chunks and
     vault records are deleted after; the walk is audit-logged throughout.
"""
from __future__ import annotations

import hashlib
import json
import sqlite3
from dataclasses import asdict, dataclass, field
from datetime import datetime, timezone


# --- Records ---------------------------------------------------------------

@dataclass(frozen=True)
class DocumentProvenance:
    doc_id: str
    source_system: str
    source_id: str
    source_version: str
    checksum_sha256: str
    size_bytes: int
    mime_type: str
    ingested_at: str                      # ISO-8601 UTC
    uploaded_by: str | None = None


@dataclass(frozen=True)
class Tombstone:
    doc_id: str
    source_system: str
    source_id: str
    checksum_sha256: str
    tombstoned_at: str                    # ISO-8601 UTC
    reason: str                           # "user_erasure" | "legal_takedown" | "internal"
    requested_by: str
    evidence: str                         # pointer to the request's audit record


# --- Provenance + tombstone store (SQLite-backed) --------------------------

_SCHEMA = """
CREATE TABLE IF NOT EXISTS provenance (
    doc_id          TEXT PRIMARY KEY,
    source_system   TEXT NOT NULL,
    source_id       TEXT NOT NULL,
    source_version  TEXT NOT NULL,
    checksum_sha256 TEXT NOT NULL,
    size_bytes      INTEGER NOT NULL,
    mime_type       TEXT NOT NULL,
    ingested_at     TEXT NOT NULL,
    uploaded_by     TEXT
);
CREATE INDEX IF NOT EXISTS provenance_source_idx
  ON provenance (source_system, source_id, checksum_sha256);

CREATE TABLE IF NOT EXISTS tombstones (
    -- keyed on (source_system, source_id, checksum) — the re-ingest guard
    -- is a tuple-lookup, not a doc_id lookup, so a re-fetch of the same
    -- bytes is blocked even though the doc_id would be freshly generated.
    source_system   TEXT NOT NULL,
    source_id       TEXT NOT NULL,
    checksum_sha256 TEXT NOT NULL,
    doc_id          TEXT NOT NULL,
    tombstoned_at   TEXT NOT NULL,
    reason          TEXT NOT NULL,
    requested_by    TEXT NOT NULL,
    evidence        TEXT NOT NULL,
    PRIMARY KEY (source_system, source_id, checksum_sha256)
);
"""


class ProvenanceStore:
    def __init__(self, path: str = ":memory:") -> None:
        self.conn = sqlite3.connect(path)
        self.conn.row_factory = sqlite3.Row
        self.conn.executescript(_SCHEMA)
        self.conn.commit()

    # --- provenance ---
    def insert_provenance(self, p: DocumentProvenance) -> None:
        self.conn.execute(
            """INSERT INTO provenance VALUES
               (:doc_id, :source_system, :source_id, :source_version,
                :checksum_sha256, :size_bytes, :mime_type, :ingested_at,
                :uploaded_by)""",
            asdict(p),
        )
        self.conn.commit()

    def get_provenance(self, doc_id: str) -> DocumentProvenance | None:
        row = self.conn.execute(
            "SELECT * FROM provenance WHERE doc_id = ?", (doc_id,)
        ).fetchone()
        if row is None:
            return None
        return DocumentProvenance(**dict(row))

    def delete_provenance(self, doc_id: str) -> None:
        # Provenance is retained independently of chunk lifetime (chapter 05);
        # we expose delete for the few cases a legal takedown requires a hard
        # removal of the provenance row itself. The tombstone remains.
        self.conn.execute("DELETE FROM provenance WHERE doc_id = ?", (doc_id,))
        self.conn.commit()

    # --- tombstones ---
    def insert_tombstone(self, t: Tombstone) -> None:
        self.conn.execute(
            """INSERT OR IGNORE INTO tombstones VALUES
               (:source_system, :source_id, :checksum_sha256, :doc_id,
                :tombstoned_at, :reason, :requested_by, :evidence)""",
            asdict(t),
        )
        self.conn.commit()

    def find_tombstone(
        self, source_system: str, source_id: str, checksum_sha256: str,
    ) -> Tombstone | None:
        row = self.conn.execute(
            """SELECT * FROM tombstones
               WHERE source_system = ? AND source_id = ? AND checksum_sha256 = ?""",
            (source_system, source_id, checksum_sha256),
        ).fetchone()
        if row is None:
            return None
        return Tombstone(**dict(row))


# --- Dependent stores (stubs) ----------------------------------------------

@dataclass
class ChunkStore:
    """Chapter-01 shape, stubbed to an in-memory dict keyed by doc_id so this
    lab stays dependency-free. A real deployment substitutes pgvector /
    Pinecone / Qdrant / Weaviate; the ingest-side code above is unchanged."""
    chunks: dict[str, list[dict]] = field(default_factory=dict)

    def write_chunks(self, doc_id: str, chunk_records: list[dict]) -> None:
        self.chunks.setdefault(doc_id, []).extend(chunk_records)

    def delete_for_doc(self, doc_id: str) -> int:
        removed = len(self.chunks.pop(doc_id, []))
        return removed


@dataclass
class VaultStub:
    records: dict[str, str] = field(default_factory=dict)

    def put(self, token: str, value: str) -> None:
        self.records[token] = value

    def delete(self, token: str) -> bool:
        return self.records.pop(token, None) is not None


@dataclass
class AuditLog:
    """Append-only; chapter 03's audit-stream shape."""
    entries: list[dict] = field(default_factory=list)

    def write(self, event: str, **fields: object) -> None:
        self.entries.append({"event": event, **fields})


# --- Ingest with the tombstone guard ---------------------------------------

@dataclass(frozen=True)
class RawDocument:
    source_system: str
    source_id: str
    source_version: str
    uploaded_by: str | None
    content: bytes
    mime_type: str

    @property
    def checksum_sha256(self) -> str:
        return hashlib.sha256(self.content).hexdigest()


@dataclass(frozen=True)
class IngestResult:
    status: str                           # "ingested" | "blocked_by_tombstone"
    doc_id: str | None
    tombstone: Tombstone | None


def _now_utc() -> str:
    return datetime.now(timezone.utc).isoformat(timespec="seconds")


def _derive_doc_id(doc: RawDocument) -> str:
    return hashlib.blake2b(
        f"{doc.source_system}|{doc.source_id}|{doc.checksum_sha256}".encode(),
        digest_size=16,
    ).hexdigest()


def ingest(
    doc: RawDocument,
    provenance: ProvenanceStore,
    chunks: ChunkStore,
    vault: VaultStub,
    audit: AuditLog,
    now_iso: str | None = None,
) -> IngestResult:
    """Chapter 05's `ingest()` guard pattern.

    Step 1 — check the tombstone store. If `(source_system, source_id,
    checksum_sha256)` matches, abort and audit-log the attempt. The guard
    is a tuple lookup on exactly those three fields so a re-fetched copy of
    the same bytes short-circuits even when the pipeline would freshly
    generate a new `doc_id`.

    Step 2 — if admitted, write the provenance row, the chunks, and a
    vault token for the raw text (per chapter 03's redact-before-log /
    vault pattern applied to the ingest side as chapter 05 describes).
    """
    ts = now_iso or _now_utc()
    existing = provenance.find_tombstone(
        source_system=doc.source_system,
        source_id=doc.source_id,
        checksum_sha256=doc.checksum_sha256,
    )
    if existing is not None:
        audit.write(
            "ingest_blocked_by_tombstone",
            source_system=doc.source_system,
            source_id=doc.source_id,
            checksum_sha256=doc.checksum_sha256,
            tombstone_doc_id=existing.doc_id,
            reason=existing.reason,
            at=ts,
        )
        return IngestResult(status="blocked_by_tombstone", doc_id=None, tombstone=existing)

    doc_id = _derive_doc_id(doc)
    provenance.insert_provenance(DocumentProvenance(
        doc_id=doc_id,
        source_system=doc.source_system,
        source_id=doc.source_id,
        source_version=doc.source_version,
        checksum_sha256=doc.checksum_sha256,
        size_bytes=len(doc.content),
        mime_type=doc.mime_type,
        ingested_at=ts,
        uploaded_by=doc.uploaded_by,
    ))
    chunks.write_chunks(doc_id, [
        # The lab stubs chunking to one record per doc; a real pipeline splits
        # the bytes into text chunks, embeds them, and writes one record per.
        {"chunk_id": f"{doc_id}-0", "doc_id": doc_id,
         "text": doc.content.decode("utf-8", errors="replace")},
    ])
    vault.put(token=f"vault-{doc_id}",
              value=doc.content.decode("utf-8", errors="replace"))
    audit.write(
        "ingest_ok", doc_id=doc_id,
        source_system=doc.source_system, source_id=doc.source_id,
        checksum_sha256=doc.checksum_sha256, at=ts,
    )
    return IngestResult(status="ingested", doc_id=doc_id, tombstone=None)


# --- The deletion walk -----------------------------------------------------

@dataclass(frozen=True)
class DeletionResult:
    tombstone_written: bool
    chunks_deleted: int
    vault_record_deleted: bool


def tombstone_and_delete(
    doc_id: str,
    reason: str,
    requested_by: str,
    evidence: str,
    provenance: ProvenanceStore,
    chunks: ChunkStore,
    vault: VaultStub,
    audit: AuditLog,
    now_iso: str | None = None,
) -> DeletionResult:
    """Chapter 05 deletion walk:

      1. Resolve the provenance row for the doc.
      2. Write the tombstone record FIRST (durable, immutable).
      3. Delete chunks for the doc.
      4. Purge the vault record.
      5. Audit-log throughout.

    Backup replay (step 6 in chapter 05) is outside this lab's scope; it
    is a deployment-level operational hook that reads the tombstone table
    on restore.
    """
    ts = now_iso or _now_utc()
    prov = provenance.get_provenance(doc_id)
    if prov is None:
        audit.write("tombstone_skipped_unknown_doc", doc_id=doc_id, at=ts)
        return DeletionResult(False, 0, False)

    # Step 2 — tombstone FIRST so the operation is recoverable after a
    # partial failure on steps 3/4. The tombstone is the durable statement
    # of intent; a later retry of the delete walk is idempotent.
    provenance.insert_tombstone(Tombstone(
        doc_id=doc_id,
        source_system=prov.source_system,
        source_id=prov.source_id,
        checksum_sha256=prov.checksum_sha256,
        tombstoned_at=ts,
        reason=reason,
        requested_by=requested_by,
        evidence=evidence,
    ))
    audit.write("tombstone_written", doc_id=doc_id, reason=reason,
                requested_by=requested_by, at=ts)

    # Step 3 — chunks.
    removed = chunks.delete_for_doc(doc_id)
    audit.write("chunks_deleted", doc_id=doc_id, count=removed, at=ts)

    # Step 4 — vault.
    vault_deleted = vault.delete(f"vault-{doc_id}")
    audit.write("vault_record_deleted", doc_id=doc_id, deleted=vault_deleted, at=ts)

    return DeletionResult(
        tombstone_written=True,
        chunks_deleted=removed,
        vault_record_deleted=vault_deleted,
    )


# --- CLI for a manual smoke run --------------------------------------------

def _demo() -> int:
    prov = ProvenanceStore(":memory:")
    cs = ChunkStore()
    v = VaultStub()
    a = AuditLog()

    doc = RawDocument(
        source_system="sharepoint",
        source_id="doc-42",
        source_version="etag-v1",
        uploaded_by="alice",
        content=b"Confidential finance brief for FY25 close.",
        mime_type="text/plain",
    )

    r1 = ingest(doc, prov, cs, v, a, now_iso="2026-12-21T10:00:00+00:00")
    print(f"first ingest: status={r1.status} doc_id={r1.doc_id}")

    d = tombstone_and_delete(
        doc_id=r1.doc_id, reason="user_erasure",
        requested_by="dpo@example.test",
        evidence="dsr-ticket-1247",
        provenance=prov, chunks=cs, vault=v, audit=a,
        now_iso="2026-12-21T10:05:00+00:00",
    )
    print(f"delete walk: tombstone={d.tombstone_written} "
          f"chunks={d.chunks_deleted} vault={d.vault_record_deleted}")

    # Re-fetch the exact same bytes — should be blocked.
    r2 = ingest(doc, prov, cs, v, a, now_iso="2026-12-21T10:10:00+00:00")
    print(f"re-ingest same bytes: status={r2.status}")

    # Fetch a new version (different checksum) — should be admitted.
    doc_v2 = RawDocument(
        source_system="sharepoint",
        source_id="doc-42",
        source_version="etag-v2",
        uploaded_by="alice",
        content=b"Confidential finance brief for FY25 close. Updated 2026-12-21.",
        mime_type="text/plain",
    )
    r3 = ingest(doc_v2, prov, cs, v, a, now_iso="2026-12-21T10:15:00+00:00")
    print(f"re-ingest new version: status={r3.status} doc_id={r3.doc_id}")

    print("\naudit trail:")
    for row in a.entries:
        print(f"  {json.dumps(row, sort_keys=True)}")

    ok = (r1.status == "ingested"
          and d.tombstone_written
          and r2.status == "blocked_by_tombstone"
          and r3.status == "ingested")
    print(f"\nRESULT: {'pass' if ok else 'fail'}")
    return 0 if ok else 1


if __name__ == "__main__":
    import sys
    sys.exit(_demo())
```

The file is ~260 lines. Nothing in it is magic — read it end-to-end before running.

## Step 3 — Run the smoke demo

```bash
python3 tombstone.py
```

**Expected:**

```
first ingest: status=ingested doc_id=<hex>
delete walk: tombstone=True chunks=1 vault=True
re-ingest same bytes: status=blocked_by_tombstone
re-ingest new version: status=ingested doc_id=<new hex>

audit trail:
  {"at": "2026-12-21T10:00:00+00:00", "checksum_sha256": "...", "doc_id": "...", "event": "ingest_ok", ...}
  {"at": "2026-12-21T10:05:00+00:00", "doc_id": "...", "event": "tombstone_written", "reason": "user_erasure", "requested_by": "dpo@example.test"}
  {"at": "2026-12-21T10:05:00+00:00", "count": 1, "doc_id": "...", "event": "chunks_deleted"}
  {"at": "2026-12-21T10:05:00+00:00", "deleted": true, "doc_id": "...", "event": "vault_record_deleted"}
  {"at": "2026-12-21T10:10:00+00:00", "checksum_sha256": "...", "event": "ingest_blocked_by_tombstone", ...}
  {"at": "2026-12-21T10:15:00+00:00", "checksum_sha256": "...", "doc_id": "...", "event": "ingest_ok", ...}

RESULT: pass
```

Three things to confirm by eye:

- **The tombstone is written before the chunk deletion** — read the audit trail top-to-bottom; `tombstone_written` precedes `chunks_deleted`. This is the chapter-05 "tombstone first so the operation is recoverable" invariant.
- **Re-ingest of identical bytes is blocked**, without a chunk write, without a vault write, and with an audit row that names the tombstone that caused the short-circuit.
- **Re-ingest of a new version (different checksum) is admitted**, because the tombstone is per-version keyed on `(source_system, source_id, checksum_sha256)`. The chapter calls this out explicitly; a URL-level ban would be a different design (and the system card would state which you chose).

## Step 4 — Write the test suite

Open `test_tombstone.py` and paste:

```python
"""Tests for the tombstone record, deletion walk, and re-ingest guard."""
from __future__ import annotations

import pytest

from tombstone import (
    AuditLog,
    ChunkStore,
    DocumentProvenance,
    ProvenanceStore,
    RawDocument,
    Tombstone,
    VaultStub,
    ingest,
    tombstone_and_delete,
)


# --- Fixtures ---------------------------------------------------------------

@pytest.fixture
def stores(tmp_path):
    prov = ProvenanceStore(str(tmp_path / "prov.sqlite"))
    return prov, ChunkStore(), VaultStub(), AuditLog()


@pytest.fixture
def doc_v1() -> RawDocument:
    return RawDocument(
        source_system="sharepoint",
        source_id="doc-42",
        source_version="etag-v1",
        uploaded_by="alice",
        content=b"Confidential finance brief for FY25 close.",
        mime_type="text/plain",
    )


@pytest.fixture
def doc_v2() -> RawDocument:
    return RawDocument(
        source_system="sharepoint",
        source_id="doc-42",
        source_version="etag-v2",
        uploaded_by="alice",
        content=b"Confidential finance brief for FY25 close. Updated 2026-12-21.",
        mime_type="text/plain",
    )


# --- Fresh ingest -----------------------------------------------------------

def test_fresh_ingest_writes_provenance_chunks_and_vault(stores, doc_v1):
    prov, chunks, vault, audit = stores
    r = ingest(doc_v1, prov, chunks, vault, audit)

    assert r.status == "ingested" and r.doc_id is not None
    assert prov.get_provenance(r.doc_id) is not None
    assert r.doc_id in chunks.chunks
    assert f"vault-{r.doc_id}" in vault.records
    assert any(e["event"] == "ingest_ok" for e in audit.entries)


def test_two_different_sources_produce_distinct_doc_ids(stores, doc_v1):
    prov, chunks, vault, audit = stores
    other = RawDocument(
        source_system="confluence", source_id="page-7", source_version="v1",
        uploaded_by="bob", content=b"Different content.", mime_type="text/plain",
    )
    r1 = ingest(doc_v1, prov, chunks, vault, audit)
    r2 = ingest(other, prov, chunks, vault, audit)
    assert r1.doc_id != r2.doc_id


# --- Deletion walk ----------------------------------------------------------

def test_delete_walk_writes_tombstone_first(stores, doc_v1):
    prov, chunks, vault, audit = stores
    r = ingest(doc_v1, prov, chunks, vault, audit)

    tombstone_and_delete(
        doc_id=r.doc_id, reason="user_erasure",
        requested_by="dpo@example.test", evidence="dsr-ticket-1247",
        provenance=prov, chunks=chunks, vault=vault, audit=audit,
    )

    events = [e["event"] for e in audit.entries]
    ts_idx = events.index("tombstone_written")
    chunks_idx = events.index("chunks_deleted")
    vault_idx = events.index("vault_record_deleted")
    assert ts_idx < chunks_idx < vault_idx, (
        "chapter 05: tombstone must be durable before chunks or vault are touched"
    )


def test_delete_walk_removes_chunks_and_vault_record(stores, doc_v1):
    prov, chunks, vault, audit = stores
    r = ingest(doc_v1, prov, chunks, vault, audit)
    assert r.doc_id in chunks.chunks
    assert f"vault-{r.doc_id}" in vault.records

    d = tombstone_and_delete(
        doc_id=r.doc_id, reason="user_erasure",
        requested_by="dpo@example.test", evidence="dsr-ticket-1247",
        provenance=prov, chunks=chunks, vault=vault, audit=audit,
    )

    assert d.chunks_deleted == 1
    assert d.vault_record_deleted is True
    assert r.doc_id not in chunks.chunks
    assert f"vault-{r.doc_id}" not in vault.records


def test_delete_walk_on_unknown_doc_is_noop(stores):
    prov, chunks, vault, audit = stores
    d = tombstone_and_delete(
        doc_id="does-not-exist", reason="internal",
        requested_by="admin", evidence="ticket-X",
        provenance=prov, chunks=chunks, vault=vault, audit=audit,
    )
    assert not d.tombstone_written
    assert d.chunks_deleted == 0
    assert d.vault_record_deleted is False
    # And the attempt is audit-logged so it is not a silent no-op.
    assert any(
        e["event"] == "tombstone_skipped_unknown_doc" for e in audit.entries
    )


# --- Re-ingest guard --------------------------------------------------------

def test_reingest_same_bytes_blocked_by_tombstone(stores, doc_v1):
    prov, chunks, vault, audit = stores
    r1 = ingest(doc_v1, prov, chunks, vault, audit)
    tombstone_and_delete(
        doc_id=r1.doc_id, reason="user_erasure",
        requested_by="dpo@example.test", evidence="dsr-ticket-1247",
        provenance=prov, chunks=chunks, vault=vault, audit=audit,
    )

    r2 = ingest(doc_v1, prov, chunks, vault, audit)
    assert r2.status == "blocked_by_tombstone"
    assert r2.doc_id is None
    assert r2.tombstone is not None
    assert r2.tombstone.checksum_sha256 == doc_v1.checksum_sha256
    # No chunks or vault records should have been written by the blocked ingest.
    assert r1.doc_id not in chunks.chunks
    assert f"vault-{r1.doc_id}" not in vault.records
    # Audit trail records the blocked attempt separately from the original ingest.
    assert any(e["event"] == "ingest_blocked_by_tombstone" for e in audit.entries)


def test_reingest_new_version_of_same_source_is_admitted(stores, doc_v1, doc_v2):
    """Chapter 05: the tombstone is a per-version block, not a URL-level ban.
    A fetch of the same (source_system, source_id) whose bytes have changed
    MUST be admitted for the pre-scan to apply policy to the new content."""
    prov, chunks, vault, audit = stores
    r1 = ingest(doc_v1, prov, chunks, vault, audit)
    tombstone_and_delete(
        doc_id=r1.doc_id, reason="user_erasure",
        requested_by="dpo@example.test", evidence="dsr-ticket-1247",
        provenance=prov, chunks=chunks, vault=vault, audit=audit,
    )

    assert doc_v1.checksum_sha256 != doc_v2.checksum_sha256
    r3 = ingest(doc_v2, prov, chunks, vault, audit)
    assert r3.status == "ingested"
    assert r3.doc_id is not None
    # And the new doc's chunks are present.
    assert r3.doc_id in chunks.chunks


def test_reingest_is_idempotent_across_multiple_attempts(stores, doc_v1):
    """Repeated re-ingests of the same tombstoned bytes keep returning
    `blocked_by_tombstone` and never leak chunks."""
    prov, chunks, vault, audit = stores
    r1 = ingest(doc_v1, prov, chunks, vault, audit)
    tombstone_and_delete(
        doc_id=r1.doc_id, reason="user_erasure",
        requested_by="dpo@example.test", evidence="dsr-ticket-1247",
        provenance=prov, chunks=chunks, vault=vault, audit=audit,
    )

    for _ in range(5):
        r = ingest(doc_v1, prov, chunks, vault, audit)
        assert r.status == "blocked_by_tombstone"
    assert not chunks.chunks


# --- Tombstone key shape ---------------------------------------------------

def test_tombstone_key_is_source_system_source_id_checksum(stores, doc_v1):
    """The re-ingest guard must use the (source_system, source_id, checksum)
    triple — not the doc_id alone — so a re-fetch whose doc_id would be
    freshly derived is still blocked."""
    prov, chunks, vault, audit = stores
    r1 = ingest(doc_v1, prov, chunks, vault, audit)
    tombstone_and_delete(
        doc_id=r1.doc_id, reason="internal",
        requested_by="admin", evidence="ticket-internal",
        provenance=prov, chunks=chunks, vault=vault, audit=audit,
    )

    t = prov.find_tombstone(
        source_system=doc_v1.source_system,
        source_id=doc_v1.source_id,
        checksum_sha256=doc_v1.checksum_sha256,
    )
    assert t is not None and t.reason == "internal"

    # A nearby key must not resolve.
    assert prov.find_tombstone("sharepoint", "doc-42", "0" * 64) is None
    assert prov.find_tombstone("confluence", "doc-42", doc_v1.checksum_sha256) is None
```

Run:

```bash
pytest -q test_tombstone.py
```

**Expected:**

```
.........                                                                [100%]
9 passed in 0.XXs
```

Fast (well under a second) — SQLite in a `tmp_path` and no network dependency is the point.

## Step 5 — Watch the ordering invariant fail if you reorder the walk

To feel the "tombstone first" invariant, temporarily reorder `tombstone_and_delete` so chunks are deleted before the tombstone is written:

```python
# in tombstone.py — swap step 2 and step 3 for a moment
removed = chunks.delete_for_doc(doc_id)
audit.write("chunks_deleted", doc_id=doc_id, count=removed, at=ts)
provenance.insert_tombstone(Tombstone(...))    # tombstone now AFTER chunks
audit.write("tombstone_written", ...)
```

Re-run the ordering test:

```bash
pytest -q test_tombstone.py::test_delete_walk_writes_tombstone_first
```

**Expected (failing):**

```
FAILED test_tombstone.py::test_delete_walk_writes_tombstone_first
    AssertionError: chapter 05: tombstone must be durable before chunks or
    vault are touched
```

Three teaching points:

- **The ordering is not cosmetic.** If step 3 (chunks) or step 4 (vault) crashes before step 2 (tombstone), you have a partial deletion with no durable record that a takedown was ever attempted. The re-ingest guard then lets the same bytes back in on the next fetch, and the audit cannot answer "did we delete D?".
- **Writing the tombstone first is cheap.** One row in the provenance store before any destructive action is a small operational cost for a large recovery guarantee.
- **Restore the correct order before continuing.** The lab's intent is not to leave the ordering broken.

## Step 6 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the surface you will defend.

- **Log-reference scrub hook.** Add a `scrub_log_references(doc_id, logs)` step between chunks and vault in `tombstone_and_delete`. `logs` is a list of operational log rows; the step replaces `top_k_chunk_ids` entries that reference the deleted doc with a `"<tombstoned>"` sentinel. Chapter 05's deletion walk, step 4, is the source.
- **Backup-replay list.** Have `tombstone_and_delete` append the tombstone key to an in-memory `backup_replay_queue`; expose a `replay_queue_snapshot()` that returns the current list. The system card's "backup replay" claim cites a queue of this shape. Chapter 05's "Scheduled backup replay" invariant.
- **URL-level vs per-version choice.** Add a `url_level` flag to the `ingest()` guard that short-circuits on `(source_system, source_id)` alone when set, ignoring the checksum. Document the trade-off — URL-level ban blocks a legitimate re-uploaded updated version; per-version admits an attacker who tweaks a byte. Chapter 05 explicitly says "both patterns exist; pick the one that fits the use case".
- **Deduplication alias.** Before writing a new provenance row, check for an existing `doc_id` with the same `checksum_sha256` and reuse it, recording the new `source_id` as an alias in a `provenance_aliases` table. Chapter 05's "Deduplication" section.

Add the extension plus the matching pytest coverage; re-run `pytest -q test_tombstone.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 tombstone.py` prints `RESULT: pass` and an audit trail whose first tombstone-related row is `tombstone_written`, strictly before `chunks_deleted` and `vault_record_deleted`.
- [ ] `pytest -q test_tombstone.py` is green, including the Step 6 extension's test.
- [ ] The Step 5 reorder-and-break drill produces a failing `test_delete_walk_writes_tombstone_first` — you have seen the invariant assert.
- [ ] You can state, without rereading chapter 05, why the re-ingest guard keys on `(source_system, source_id, checksum_sha256)` rather than `doc_id` (a re-fetch would generate a fresh `doc_id` and bypass a doc-id-keyed guard entirely) and why the tombstone is written **before** the chunks are deleted (recoverability on partial failure).
- [ ] Your checkpoint commentary names one chapter-06 system-card claim this harness would directly support — for example, section 7.5's "Takedowns write an immutable tombstone keyed on (source_system, source_id, checksum_sha256), delete chunks, purge vault records, scrub log references, invalidate caches, and schedule backup replay. The re-ingest guard rejects any attempted re-ingest of a tombstoned content hash."

Keep the folder — this harness is the ingest-side artefact a chapter-06 system card's section 7 ("Corpus ingest and provenance") and section 8 ("Erasure and takedown") cite by pointer, and the runnable evidence a privacy officer can run end-to-end during a DPIA review.
