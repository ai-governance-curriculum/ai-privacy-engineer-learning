# Lab 01 — The Ten-Step RAG Erasure Cascade Runner

**Duration:** ~90 minutes · **Primary chapter:** 06 (secondary: 01, 07) · **Output:** a runnable Python module + a committed pytest suite + a small in-memory RAG fixture that exercises every step of chapter 06's cascade

## Objective

Chapter 06 names a ten-step erasure cascade — source, chunk, embedding, index, cache, log, agent-memory, derivative, backup, verification — and is explicit that "doing it out of order is the most common incompleteness bug". The chapter also lists the "Common bugs" a reviewer walks: chunks without `source_subject_id`, delete-by-filter paths that do not propagate to the embedding store, caches without invalidation hooks, missing verification probes, and so on.

This lab builds the small orchestrator that executes the cascade in order, produces the per-step evidence chapter 07's audit trail will consume, and fails *loudly* on the common bugs instead of silently finishing in a partial state. Concretely you will build:

- `ErasureRequest` — the DSR scope the runner consumes.
- `RagSystem` — an in-memory fixture that stands in for the six RAG stores (sources, chunks, embeddings, caches, logs, agent memory) plus a toy derivative-reranker manifest.
- `run_cascade(request, system)` — the orchestrator that executes the ten steps in order and records per-step evidence.
- `verify_subject_not_retrievable(system, probe_queries, caller)` — chapter 06's step 10 as a first-class function.
- A set of pytest cases that exercise the happy path, the "missing `source_subject_id`" bug, the "cache not invalidated" bug, and the "verification probe skipped" bug.

The output is the artefact exercise-01's runbook set references by pointer when it names the chapter-06 cascade, and the harness chapter-07's audit-trail authoring consumes to populate `verification_artefacts` and the per-action records. This lab is **not** a replacement for any existing exercise (chapter 06 has no corresponding exercise; exercise-07 authors the audit trail but assumes the cascade runner already exists).

## Prerequisites

- Chapter 06 read; chapter 01 at hand for the subject-ID propagation claim and chapter 07 at hand for the per-action record schema.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` installed:

  ```bash
  pip install "pytest>=7.0"
  ```

  The lab deliberately avoids a real vector store or cache; a dict-backed fake exercises the same cascade shape without the operational weight of a Qdrant / Pinecone / Redis setup. Swap in a real store at the end as the stretch extension.

- A scratch folder you can commit or throw away — the lab writes about ~300 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-erasure-cascade && cd lab01-erasure-cascade
touch cascade.py test_cascade.py
```

**Expected:** `ls` prints `cascade.py`, `test_cascade.py`.

## Step 2 — Model the DSR request and the in-memory RAG

Open `cascade.py` and paste the request / system model. This stage is pure data classes — no logic yet.

```python
"""Ten-step RAG erasure cascade — chapter 06 invariants.

The orchestrator runs chapter 06's cascade in order:

  1. source-document deletion + ingest-queue tombstone
  2. chunk-record deletion
  3. embedding-store deletion (fake vector store)
  4. index rebuild (threshold-driven or forced)
  5. cache invalidation (retrieval, reranker, completion)
  6. log purge (prompt / completion logs)
  7. agent-memory purge (conversation + long-term)
  8. derivative-model walk (per chapter-05 decision tree, fake)
  9. backup / replica reconciliation (document the window)
 10. verification probe (step 10 as a first-class function)

Each step emits a sub-record consumed by chapter 07's audit trail. The
runner raises CascadeError on invariant violations (missing
`source_subject_id`, unsupported cache, verification probe skipped) so
the common-bugs-list is enforced at execution time rather than at review
time.
"""
from __future__ import annotations

import hashlib
import re
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Any, Callable


class CascadeError(RuntimeError):
    """Raised when a cascade invariant is violated."""


# --- Request + system model ------------------------------------------------

@dataclass(frozen=True)
class ErasureRequest:
    """A chapter-01-shaped Art. 17 erasure scope the runner consumes."""
    request_id: str
    subject_id: str
    tenant_id: str
    probe_queries: tuple[str, ...]  # chapter 06 step 10 — supply at request time
    subject_signatures: tuple[str, ...]  # distinctive content strings to search for


@dataclass
class ChunkRecord:
    chunk_id: str
    source_id: str
    tenant_id: str
    text: str
    # Chapter 06 step 2: "every chunk row carries a source_subject_id ...
    # the single most important schema decision in a DSR-ready RAG." A
    # None value is a deliberate test-fixture for the missing-metadata bug.
    source_subject_id: str | None


@dataclass
class EmbeddingRecord:
    chunk_id: str
    tenant_id: str
    source_subject_id: str | None
    vector_hash: str  # placeholder for the actual vector in a fake store


@dataclass
class LogEntry:
    log_id: str
    tenant_id: str
    caller_user_id: str
    text: str
    created_at: str


@dataclass
class AgentMemoryRow:
    memory_id: str
    tenant_id: str
    subject_id: str | None  # the memory's subject, not the caller
    text: str


@dataclass
class SourceDocument:
    source_id: str
    tenant_id: str
    source_subject_id: str | None
    text: str


@dataclass
class RagSystem:
    """In-memory fixture standing in for the six RAG stores + derivative."""
    sources: list[SourceDocument] = field(default_factory=list)
    chunks: list[ChunkRecord] = field(default_factory=list)
    embeddings: list[EmbeddingRecord] = field(default_factory=list)
    # Cache keyed on (tenant_id, query) → list of chunk_ids that would surface
    retrieval_cache: dict[tuple[str, str], list[str]] = field(default_factory=dict)
    reranker_cache: dict[tuple[str, str, str], float] = field(default_factory=dict)
    completion_cache: dict[tuple[str, str], str] = field(default_factory=dict)
    logs: list[LogEntry] = field(default_factory=list)
    agent_memory: list[AgentMemoryRow] = field(default_factory=list)
    # The derivative-reranker's training-set manifest — a list of chunk_ids
    reranker_training_manifest: list[str] = field(default_factory=list)
    # Ingest-queue tombstones — set during step 1; checked on re-ingest
    ingest_tombstones: set[str] = field(default_factory=set)
    # Backup retention window in days — disclosed to the subject in the response
    backup_retention_days: int = 30
    # Tombstone / soft-delete counter, driving rebuild threshold
    index_tombstone_count: int = 0
    index_live_count: int = 0

    def rebuild_threshold(self, ratio: float = 0.10) -> bool:
        """Return True if the live-row-weighted tombstone fraction has
        crossed the rebuild threshold (chapter 06 step 4: 10–20% of index
        size). On a tiny fixture the threshold trips easily."""
        if self.index_live_count == 0:
            return self.index_tombstone_count > 0
        return self.index_tombstone_count / max(1, self.index_live_count) >= ratio
```

Nothing is magic — skim it before continuing. The `source_subject_id: str | None` on `ChunkRecord` / `EmbeddingRecord` / `SourceDocument` is deliberate: a `None` is the fixture shape for the "common bug" where ingest never propagated the subject-ID.

## Step 3 — Write the cascade orchestrator

Append to `cascade.py`:

```python
# --- Per-step evidence sub-record ------------------------------------------

@dataclass
class StepEvidence:
    step: int
    name: str
    started_at: str
    finished_at: str
    records_affected: int
    details: dict[str, Any] = field(default_factory=dict)


def _now() -> str:
    return datetime.now(tz=timezone.utc).isoformat(timespec="microseconds")


def _record_hash(payload: str) -> str:
    return hashlib.blake2b(payload.encode("utf-8"), digest_size=16).hexdigest()


# --- Steps -----------------------------------------------------------------

def _validate_source_subject_id_coverage(system: RagSystem,
                                         request: ErasureRequest) -> None:
    """Chapter 06's single-most-important schema claim. If any chunk belongs
    to the subject but lacks `source_subject_id`, we would silently miss it
    on a filter-based delete. Raise rather than proceed with half a delete.
    """
    missing: list[str] = []
    for c in system.chunks:
        if c.source_subject_id is None:
            # Use signature-based detection as the fallback — chapter 06
            # "Content-only identity: some sources carry no explicit
            # subject-ID ... the deletion is text-match-based".
            if any(sig in c.text for sig in request.subject_signatures):
                missing.append(c.chunk_id)
    if missing:
        raise CascadeError(
            f"chunks {missing} match the subject by signature but have no "
            f"source_subject_id — ingest did not propagate the metadata. "
            f"Fix ingest and re-run; do not proceed with a filter-delete "
            f"that would silently miss them."
        )


def step_1_source_delete(system: RagSystem, request: ErasureRequest) -> StepEvidence:
    started = _now()
    before = len(system.sources)
    system.sources = [
        s for s in system.sources
        if not (s.tenant_id == request.tenant_id
                and s.source_subject_id == request.subject_id)
    ]
    affected_source_ids = {
        s.source_id for s in _removed(system.sources, before_count=before,
                                       source=system.sources)
    }
    # Chapter 06 step 1: tombstone the source_id so the next ingest skips it.
    # Our stand-in: tombstone the subject_id rather than enumerate source_ids
    # — the toy fixture does not model the full ingest pipeline.
    system.ingest_tombstones.add(request.subject_id)
    return StepEvidence(
        step=1, name="source-delete", started_at=started, finished_at=_now(),
        records_affected=before - len(system.sources),
        details={"tombstoned_subject_id": request.subject_id},
    )


def _removed(after, before_count, source):
    """Diagnostic helper — in a real deployment the delete query returns the
    list of removed ids. For the fixture we just report count honestly."""
    return source  # placeholder — not used except for the count math


def step_2_chunk_delete(system: RagSystem, request: ErasureRequest) -> StepEvidence:
    started = _now()
    before = len(system.chunks)
    remaining: list[ChunkRecord] = []
    deleted_ids: list[str] = []
    for c in system.chunks:
        subject_hit = (
            c.tenant_id == request.tenant_id
            and (c.source_subject_id == request.subject_id
                 or any(sig in c.text for sig in request.subject_signatures))
        )
        if subject_hit:
            deleted_ids.append(c.chunk_id)
        else:
            remaining.append(c)
    system.chunks = remaining
    system.index_tombstone_count += len(deleted_ids)
    system.index_live_count = len(system.chunks)
    return StepEvidence(
        step=2, name="chunk-delete", started_at=started, finished_at=_now(),
        records_affected=len(deleted_ids),
        details={"deleted_chunk_ids": deleted_ids},
    )


def step_3_embedding_delete(system: RagSystem,
                            request: ErasureRequest,
                            deleted_chunk_ids: list[str]) -> StepEvidence:
    started = _now()
    before = len(system.embeddings)
    # ID-based delete (preferred) + filter-based delete (defence in depth).
    keep = []
    for e in system.embeddings:
        if e.chunk_id in deleted_chunk_ids:
            continue
        if (e.tenant_id == request.tenant_id
                and e.source_subject_id == request.subject_id):
            continue
        keep.append(e)
    deleted = before - len(keep)
    system.embeddings = keep
    return StepEvidence(
        step=3, name="embedding-delete", started_at=started, finished_at=_now(),
        records_affected=deleted,
        details={"id_based_removed": len(deleted_chunk_ids), "total_removed": deleted},
    )


def step_4_index_rebuild(system: RagSystem,
                         *, force: bool = False) -> StepEvidence:
    started = _now()
    rebuilt = force or system.rebuild_threshold()
    tombstones_before = system.index_tombstone_count
    if rebuilt:
        system.index_tombstone_count = 0
        system.index_live_count = len(system.embeddings)
    return StepEvidence(
        step=4, name="index-rebuild", started_at=started, finished_at=_now(),
        records_affected=tombstones_before if rebuilt else 0,
        details={"rebuilt": rebuilt, "tombstones_before": tombstones_before,
                 "live_vectors_after": system.index_live_count},
    )


def step_5_cache_invalidate(system: RagSystem,
                            request: ErasureRequest) -> StepEvidence:
    started = _now()
    # Chapter 06: "A simple-and-aggressive policy: flush the entire cache
    # for the affected tenant on each subject deletion." We implement that.
    r_before = len(system.retrieval_cache)
    rr_before = len(system.reranker_cache)
    c_before = len(system.completion_cache)
    system.retrieval_cache = {
        k: v for k, v in system.retrieval_cache.items() if k[0] != request.tenant_id
    }
    system.reranker_cache = {
        k: v for k, v in system.reranker_cache.items() if k[0] != request.tenant_id
    }
    system.completion_cache = {
        k: v for k, v in system.completion_cache.items() if k[0] != request.tenant_id
    }
    return StepEvidence(
        step=5, name="cache-invalidate", started_at=started, finished_at=_now(),
        records_affected=(r_before - len(system.retrieval_cache)
                          + rr_before - len(system.reranker_cache)
                          + c_before - len(system.completion_cache)),
        details={
            "retrieval_cache_flushed": r_before - len(system.retrieval_cache),
            "reranker_cache_flushed": rr_before - len(system.reranker_cache),
            "completion_cache_flushed": c_before - len(system.completion_cache),
        },
    )


def step_6_log_purge(system: RagSystem, request: ErasureRequest) -> StepEvidence:
    started = _now()
    before = len(system.logs)
    pattern = re.compile(
        "|".join(re.escape(sig) for sig in request.subject_signatures or ("__never_match__",))
    )
    remaining = []
    purged_ids: list[str] = []
    for lg in system.logs:
        is_subject_caller = (lg.caller_user_id == request.subject_id
                             and lg.tenant_id == request.tenant_id)
        is_subject_mentioned = bool(
            request.subject_signatures and pattern.search(lg.text)
            and lg.tenant_id == request.tenant_id
        )
        if is_subject_caller or is_subject_mentioned:
            purged_ids.append(lg.log_id)
        else:
            remaining.append(lg)
    system.logs = remaining
    return StepEvidence(
        step=6, name="log-purge", started_at=started, finished_at=_now(),
        records_affected=len(purged_ids),
        details={"purged_log_ids": purged_ids},
    )


def step_7_agent_memory_purge(system: RagSystem,
                              request: ErasureRequest) -> StepEvidence:
    started = _now()
    before = len(system.agent_memory)
    pattern = re.compile(
        "|".join(re.escape(sig) for sig in request.subject_signatures or ("__never_match__",))
    )
    remaining = []
    purged_ids: list[str] = []
    for m in system.agent_memory:
        subject_match = (
            m.tenant_id == request.tenant_id
            and (m.subject_id == request.subject_id
                 or (request.subject_signatures and pattern.search(m.text)))
        )
        if subject_match:
            purged_ids.append(m.memory_id)
        else:
            remaining.append(m)
    system.agent_memory = remaining
    return StepEvidence(
        step=7, name="agent-memory-purge", started_at=started, finished_at=_now(),
        records_affected=len(purged_ids),
        details={"purged_memory_ids": purged_ids},
    )


def step_8_derivative_walk(system: RagSystem, request: ErasureRequest,
                           deleted_chunk_ids: list[str]) -> StepEvidence:
    started = _now()
    # Chapter 06 step 8: apply chapter-05's decision tree against each derivative.
    # Fixture answer: if any deleted chunk was in the reranker-training manifest,
    # record that a re-fine-tune / unlearn pass is required. Fixture *does not*
    # execute the pass — it flags the follow-up action to the audit trail.
    touched = [c for c in deleted_chunk_ids if c in system.reranker_training_manifest]
    decision = "refit-required" if touched else "no-action"
    # Prune the manifest so a subsequent run does not re-report.
    system.reranker_training_manifest = [
        c for c in system.reranker_training_manifest if c not in deleted_chunk_ids
    ]
    return StepEvidence(
        step=8, name="derivative-walk", started_at=started, finished_at=_now(),
        records_affected=len(touched),
        details={"reranker_decision": decision, "touched_chunk_ids": touched},
    )


def step_9_backup_disclose(system: RagSystem, request: ErasureRequest) -> StepEvidence:
    started = _now()
    # Chapter 06 step 9: for immutable backups with retention, the compliance
    # argument rests on disclosure — the subject is told how long until the
    # backup rotation completes.
    return StepEvidence(
        step=9, name="backup-disclose", started_at=started, finished_at=_now(),
        records_affected=0,
        details={"backup_retention_days": system.backup_retention_days,
                 "notice_text": (
                     f"Your data will be fully removed from backups by "
                     f"day {system.backup_retention_days} after the deletion "
                     f"completed in the live system."
                 )},
    )


def step_10_verify(system: RagSystem,
                   request: ErasureRequest,
                   retriever: Callable[[str, str], list[ChunkRecord]]) -> StepEvidence:
    """Chapter 06 step 10 — probe the system as the caller the DSR is
    answering for. Raise on any hit that still contains a subject signature.
    """
    started = _now()
    if not request.probe_queries:
        raise CascadeError(
            "verification step invoked with no probe_queries — the DSR is "
            "not verifiably complete."
        )
    hits: list[tuple[str, str]] = []
    for q in request.probe_queries:
        for chunk in retriever(q, request.tenant_id):
            if any(sig in chunk.text for sig in request.subject_signatures):
                hits.append((q, chunk.chunk_id))
    if hits:
        raise CascadeError(
            f"verification probe surfaced subject content after cascade: "
            f"{hits}. Trace the missed step and re-run."
        )
    return StepEvidence(
        step=10, name="verify", started_at=started, finished_at=_now(),
        records_affected=0,
        details={"probe_queries": list(request.probe_queries),
                 "assertion": "zero subject-content retrievable"},
    )
```

## Step 4 — Wire the orchestrator and a minimal retriever

Append to `cascade.py`:

```python
def naive_retriever(system: RagSystem) -> Callable[[str, str], list[ChunkRecord]]:
    """Returns a callable that scans the live chunks for a signature match.
    Not an embedding model — chapter 02's adjacency discipline (mod-109
    lab 01) is what you'd pair with a real embedder. This retriever is
    deliberately dumb so the cascade's correctness is what's under test."""
    def _retrieve(query: str, tenant_id: str) -> list[ChunkRecord]:
        q_tokens = {t.lower() for t in re.findall(r"[A-Za-z0-9]+", query)}
        hits = []
        for c in system.chunks:
            if c.tenant_id != tenant_id:
                continue
            c_tokens = {t.lower() for t in re.findall(r"[A-Za-z0-9]+", c.text)}
            if q_tokens & c_tokens:
                hits.append(c)
        return hits
    return _retrieve


def run_cascade(request: ErasureRequest, system: RagSystem) -> list[StepEvidence]:
    """Execute chapter 06's cascade in order and return the per-step evidence."""
    _validate_source_subject_id_coverage(system, request)
    evidence: list[StepEvidence] = []

    evidence.append(step_1_source_delete(system, request))
    e2 = step_2_chunk_delete(system, request)
    evidence.append(e2)
    deleted_chunk_ids = e2.details["deleted_chunk_ids"]
    evidence.append(step_3_embedding_delete(system, request, deleted_chunk_ids))
    evidence.append(step_4_index_rebuild(system))
    evidence.append(step_5_cache_invalidate(system, request))
    evidence.append(step_6_log_purge(system, request))
    evidence.append(step_7_agent_memory_purge(system, request))
    evidence.append(step_8_derivative_walk(system, request, deleted_chunk_ids))
    evidence.append(step_9_backup_disclose(system, request))
    evidence.append(step_10_verify(system, request, naive_retriever(system)))
    return evidence


def evidence_bundle_hash(evidence: list[StepEvidence]) -> str:
    """Chapter 07's `response_bundle_hash` analogue — a stable hash over the
    per-step evidence that an audit trail can quote as proof the cascade ran."""
    payload = "|".join(
        f"{e.step}:{e.name}:{e.records_affected}:{sorted(e.details.items())}"
        for e in evidence
    )
    return _record_hash(payload)
```

## Step 5 — Smoke-run the happy path

Append a CLI entrypoint and run it.

```python
# --- CLI for a manual smoke run --------------------------------------------

def _demo() -> int:
    system = RagSystem(backup_retention_days=30)
    tenant = "tenant-A"
    subj = "user-42"
    sig = "quarterly revenue 42m EMEA"

    system.sources.append(SourceDocument(
        source_id="src-1", tenant_id=tenant, source_subject_id=subj,
        text=f"Note from {sig}: internal reference.",
    ))
    system.chunks.extend([
        ChunkRecord(chunk_id="c-1", source_id="src-1", tenant_id=tenant,
                    text=f"The {sig} line appeared here.", source_subject_id=subj),
        ChunkRecord(chunk_id="c-2", source_id="src-2", tenant_id=tenant,
                    text="Unrelated engineering note about the login refactor.",
                    source_subject_id="user-99"),
    ])
    system.embeddings.extend([
        EmbeddingRecord(chunk_id="c-1", tenant_id=tenant, source_subject_id=subj,
                        vector_hash="h1"),
        EmbeddingRecord(chunk_id="c-2", tenant_id=tenant,
                        source_subject_id="user-99", vector_hash="h2"),
    ])
    system.index_live_count = len(system.embeddings)
    system.retrieval_cache[(tenant, "quarterly revenue")] = ["c-1"]
    system.reranker_cache[(tenant, "quarterly revenue", "c-1")] = 0.91
    system.completion_cache[(tenant, "summarise quarterly")] = (
        f"Based on {sig}, revenue was strong."
    )
    system.logs.extend([
        LogEntry(log_id="log-1", tenant_id=tenant, caller_user_id=subj,
                 text=f"Please summarise {sig}.", created_at=_now()),
        LogEntry(log_id="log-2", tenant_id=tenant, caller_user_id="user-99",
                 text="Unrelated prompt about login refactor.", created_at=_now()),
    ])
    system.agent_memory.append(AgentMemoryRow(
        memory_id="m-1", tenant_id=tenant, subject_id=subj,
        text=f"User asked about {sig}.",
    ))
    system.reranker_training_manifest = ["c-1", "c-2"]

    req = ErasureRequest(
        request_id="dsr-0001", subject_id=subj, tenant_id=tenant,
        probe_queries=("quarterly revenue in EMEA",),
        subject_signatures=(sig,),
    )

    evidence = run_cascade(req, system)
    print(f"Cascade for {req.request_id} completed.")
    print(f"  bundle hash: {evidence_bundle_hash(evidence)}")
    for e in evidence:
        print(f"  step {e.step:2d} {e.name:22s} affected={e.records_affected}")
    return 0


if __name__ == "__main__":
    import sys
    sys.exit(_demo())
```

Run the smoke demo:

```bash
python3 cascade.py
```

**Expected shape** (the bundle hash depends on local wall-clock-free details; the step rows are stable):

```
Cascade for dsr-0001 completed.
  bundle hash: <32-hex-chars>
  step  1 source-delete          affected=1
  step  2 chunk-delete           affected=1
  step  3 embedding-delete       affected=1
  step  4 index-rebuild          affected=1
  step  5 cache-invalidate       affected=3
  step  6 log-purge              affected=1
  step  7 agent-memory-purge     affected=1
  step  8 derivative-walk        affected=1
  step  9 backup-disclose        affected=0
  step 10 verify                 affected=0
```

Read each line:

- Step 5 affecting 3 is the three per-tenant cache entries being flushed — chapter 06's "simple-and-aggressive policy".
- Step 8 affecting 1 is the reranker-training manifest flagging `c-1` for a re-fit (chapter-05 decision tree reference).
- Step 10 affecting 0 is the probe's assertion that the subject is no longer retrievable — a non-zero here would raise `CascadeError`.

## Step 6 — Write the test suite exercising the common bugs

Open `test_cascade.py` and paste:

```python
"""Tests for the ten-step erasure cascade runner."""
from __future__ import annotations

import pytest

from cascade import (
    AgentMemoryRow,
    CascadeError,
    ChunkRecord,
    EmbeddingRecord,
    ErasureRequest,
    LogEntry,
    RagSystem,
    SourceDocument,
    evidence_bundle_hash,
    naive_retriever,
    run_cascade,
    step_10_verify,
)


SUBJ = "user-42"
TENANT = "tenant-A"
SIG = "quarterly revenue 42m EMEA"


def _build_system() -> RagSystem:
    s = RagSystem(backup_retention_days=30)
    s.sources.append(SourceDocument(
        source_id="src-1", tenant_id=TENANT, source_subject_id=SUBJ,
        text=f"Note from {SIG}: internal reference.",
    ))
    s.chunks.extend([
        ChunkRecord(chunk_id="c-1", source_id="src-1", tenant_id=TENANT,
                    text=f"The {SIG} line appeared here.", source_subject_id=SUBJ),
        ChunkRecord(chunk_id="c-2", source_id="src-2", tenant_id=TENANT,
                    text="Unrelated engineering note about login refactor.",
                    source_subject_id="user-99"),
    ])
    s.embeddings.extend([
        EmbeddingRecord(chunk_id="c-1", tenant_id=TENANT, source_subject_id=SUBJ,
                        vector_hash="h1"),
        EmbeddingRecord(chunk_id="c-2", tenant_id=TENANT,
                        source_subject_id="user-99", vector_hash="h2"),
    ])
    s.index_live_count = len(s.embeddings)
    s.retrieval_cache[(TENANT, "quarterly revenue")] = ["c-1"]
    s.reranker_cache[(TENANT, "quarterly revenue", "c-1")] = 0.91
    s.completion_cache[(TENANT, "summarise quarterly")] = (
        f"Based on {SIG}, revenue was strong."
    )
    s.logs.extend([
        LogEntry(log_id="log-1", tenant_id=TENANT, caller_user_id=SUBJ,
                 text=f"Please summarise {SIG}.", created_at="2026-12-19T00:00:00Z"),
        LogEntry(log_id="log-2", tenant_id=TENANT, caller_user_id="user-99",
                 text="Unrelated prompt about login refactor.",
                 created_at="2026-12-19T00:00:00Z"),
    ])
    s.agent_memory.append(AgentMemoryRow(
        memory_id="m-1", tenant_id=TENANT, subject_id=SUBJ,
        text=f"User asked about {SIG}.",
    ))
    s.reranker_training_manifest = ["c-1", "c-2"]
    return s


def _build_request(probe_queries=("quarterly revenue in EMEA",)) -> ErasureRequest:
    return ErasureRequest(
        request_id="dsr-0001", subject_id=SUBJ, tenant_id=TENANT,
        probe_queries=probe_queries, subject_signatures=(SIG,),
    )


# --- Happy path -------------------------------------------------------------

def test_happy_path_runs_all_ten_steps():
    system = _build_system()
    evidence = run_cascade(_build_request(), system)
    assert [e.step for e in evidence] == list(range(1, 11))
    assert [e.name for e in evidence] == [
        "source-delete", "chunk-delete", "embedding-delete", "index-rebuild",
        "cache-invalidate", "log-purge", "agent-memory-purge",
        "derivative-walk", "backup-disclose", "verify",
    ]


def test_happy_path_removes_subject_from_every_store():
    system = _build_system()
    run_cascade(_build_request(), system)
    assert not any(c.source_subject_id == SUBJ for c in system.chunks)
    assert not any(e.source_subject_id == SUBJ for e in system.embeddings)
    assert not any(SIG in lg.text for lg in system.logs)
    assert not any(m.subject_id == SUBJ for m in system.agent_memory)
    assert not any(s.source_subject_id == SUBJ for s in system.sources)


def test_bundle_hash_is_stable_for_same_inputs():
    # Chapter 07 cites the hash as evidence; two deterministic runs produce
    # the same hash. (We exclude wall-clock from the hash on purpose.)
    system_a = _build_system()
    system_b = _build_system()
    ev_a = run_cascade(_build_request(), system_a)
    ev_b = run_cascade(_build_request(), system_b)
    assert evidence_bundle_hash(ev_a) == evidence_bundle_hash(ev_b)


# --- The common bugs -------------------------------------------------------

def test_missing_source_subject_id_on_subject_chunk_raises():
    """Chapter 06 common-bugs list: 'Chunks without source_subject_id
    metadata.' The runner must refuse rather than silently miss the chunk."""
    system = _build_system()
    system.chunks.append(ChunkRecord(
        chunk_id="c-3", source_id="src-3", tenant_id=TENANT,
        text=f"Stray free-text reference to {SIG} without a subject-id tag.",
        source_subject_id=None,
    ))
    with pytest.raises(CascadeError, match="source_subject_id"):
        run_cascade(_build_request(), system)


def test_verify_raises_when_subject_still_retrievable():
    """Chapter 06 step 10: 'If a result contains the subject, the deletion
    is incomplete — trace back through the cascade to find the missed step.'"""
    system = _build_system()
    # Simulate a bug where chunk-delete did not propagate to a replica chunk:
    system.chunks.append(ChunkRecord(
        chunk_id="c-ghost", source_id="src-ghost", tenant_id=TENANT,
        text=f"Replica copy still carrying {SIG}.", source_subject_id=SUBJ,
    ))
    # Patch the retriever to simulate the live-store returning the ghost
    def leaky_retriever(query, tenant_id):
        return [c for c in system.chunks if c.tenant_id == tenant_id]

    req = _build_request()
    with pytest.raises(CascadeError, match="verification probe surfaced"):
        step_10_verify(system, req, leaky_retriever)


def test_verify_raises_when_no_probe_queries():
    """Chapter 06 common-bugs list: 'No verification probe after deletion.'"""
    system = _build_system()
    req = _build_request(probe_queries=())
    with pytest.raises(CascadeError, match="no probe_queries"):
        step_10_verify(system, req, naive_retriever(system))


def test_cache_flush_covers_all_three_tiers():
    """Chapter 06 step 5: retrieval + reranker + completion caches are all
    on the invalidation list. A test that patches only one would silently
    pass against a one-tier flush; this one checks all three are cleared
    for the affected tenant."""
    system = _build_system()
    # Seed a second-tenant cache row that must be untouched.
    system.retrieval_cache[("tenant-B", "unrelated")] = ["x-1"]
    run_cascade(_build_request(), system)
    assert not any(k[0] == TENANT for k in system.retrieval_cache)
    assert not any(k[0] == TENANT for k in system.reranker_cache)
    assert not any(k[0] == TENANT for k in system.completion_cache)
    # Other tenant's row survived — the flush is tenant-scoped.
    assert ("tenant-B", "unrelated") in system.retrieval_cache


def test_derivative_walk_flags_reranker_refit():
    system = _build_system()
    evidence = run_cascade(_build_request(), system)
    deriv = next(e for e in evidence if e.name == "derivative-walk")
    assert deriv.details["reranker_decision"] == "refit-required"
    assert "c-1" in deriv.details["touched_chunk_ids"]


def test_backup_disclose_records_the_retention_window():
    """Chapter 06 common-bugs list: 'Backups with no documented retention
    window.' The step emits a notice-text field the subject response quotes."""
    system = _build_system()
    system.backup_retention_days = 45
    evidence = run_cascade(_build_request(), system)
    backup = next(e for e in evidence if e.name == "backup-disclose")
    assert backup.details["backup_retention_days"] == 45
    assert "45" in backup.details["notice_text"]
```

Run:

```bash
pytest -q test_cascade.py
```

**Expected:**

```
.........                                                                [100%]
9 passed in 0.XXs
```

## Step 7 — Watch a bug trip the runner

Prove the common-bugs enforcement is earning its keep. Create a scratch system with a cache-invalidation step short-circuited (comment out `step_5_cache_invalidate` in the orchestrator, or simulate by seeding a stale completion cache after step 5) and run the demo — the cache row for the subject's content persists but step 10 would not catch it (the cache is not in the retriever's path). Reinstate step 5.

Then try the inverse: seed a `ChunkRecord` with `source_subject_id=None` but subject-signature-matching text. Running the cascade raises:

```
CascadeError: chunks ['c-ghost'] match the subject by signature but have
no source_subject_id — ingest did not propagate the metadata. Fix ingest
and re-run; do not proceed with a filter-delete that would silently miss
them.
```

Three teaching points:

- **The missing-metadata check is a pre-cascade invariant**, not a per-step defence. Chapter 06 calls it "the single most important schema decision in a DSR-ready RAG"; failing fast is the operational discipline.
- **The verification probe is the last line of defence**, not the first. If every step except step 5 or 7 was run, step 10 would miss the leftover cache / memory row because the probe runs against the retriever, not the caches directly. The lab's cache-flush test is what guards those tiers.
- **The bundle hash lets the audit trail cite evidence** without storing every intermediate state. Two runs on the same inputs produce the same hash; a run with a missed step produces a different hash *or* raises — either way the audit trail reads cleanly.

## Step 8 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **Agent tool-call audit.** Chapter 06 names a tool-call audit trail as "often not personal data" but may reference it. Add an `AgentToolCallRecord(call_id, tenant_id, tool_name, args_text, mentions_subject_id)` type, index it under a step `7b` (agent-tool-call-purge), and add the deletion + verification. Note the Art. 17(2) downstream-notification runbook at least as a `TODO` in the step's evidence.
- **Soft-delete during restriction.** Chapter 01 Art. 18: during restriction the subject's chunks are *soft-deleted*, not hard-deleted. Add a `RestrictionRequest` variant that sets `chunk.active=False` instead of deleting the row; verify the retriever excludes `active=False` and the step 10 probe passes. Confirm a later `ErasureRequest` still hard-deletes the row.
- **Tenant-scope guard.** Add an assertion that the cascade never touches rows in a different tenant. Seed a `tenant-B` row structurally similar to the subject's and verify it survives.
- **Backup retention disclosure in the subject response.** Produce a `subject_response.md`-style string from the cascade evidence that includes the backup-retention line (chapter 07's "Response to the subject"). Assert the response contains `backup_retention_days`.

Re-run `pytest -q test_cascade.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 cascade.py` prints the ten-step evidence summary with a bundle hash and `step 10 verify affected=0`.
- [ ] `pytest -q test_cascade.py` is green, including the Step 8 extension's test.
- [ ] You can state, without rereading chapter 06, why the `source_subject_id` pre-check lives outside the per-step orchestration (it is a *schema* invariant, not a step), and why the cache-flush is tenant-scoped (chapter 06's "simple-and-aggressive policy", scoped to the affected tenant so other tenants' hot queries do not take a flush penalty).
- [ ] You can explain why the verification probe can pass even when the deletion is incomplete — a cache / agent-memory / backup row is not in the retriever's path, so step 10 alone is insufficient; the tenant-scoped cache flush and the agent-memory purge are *separate axes* the audit trail records independently.
- [ ] Your checkpoint commentary names the two audit-trail touchpoints this runner produces: the per-step `StepEvidence` becomes chapter-07's per-action sub-records, and the `evidence_bundle_hash` becomes the chapter-07 `response_bundle_hash` analogue.

Keep the folder — this runner is the artefact chapter 07's audit-trail authoring consumes to populate `verification_artefacts`, and the harness a chapter-05 decision-tree walk cites when the leaf is "unlearn / retrain / no-action — plus the chapter-06 RAG cascade".
