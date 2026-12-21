# Lab 01 — Semantic-Adjacency Query Generator for Cross-Tenant Negative Tests

**Duration:** ~75 minutes · **Primary chapter:** 02 (secondary: 01) · **Output:** a runnable Python module + a committed pytest suite + a tiny in-memory index fixture

## Objective

Chapter 02 is explicit that the hardest part of writing a case-1 cross-tenant test well is producing a query that *would* retrieve the forbidden chunk if the filter were removed. A query that is semantically unrelated to the chunk makes the test pass for the wrong reason — "it proves the embedding model has reasonable recall", not isolation. This lab builds the small tool that produces those queries, plus the discipline that proves they are semantically adjacent before they are used in a negative test.

Concretely you will build:

- `query_variants(chunk_text, k)` — produces `k` queries derived from the chunk under the three tactics chapter 02 names (paraphrase, verbatim, known-high-recall probe).
- `is_adjacent(query, chunk, embedder, threshold)` — a cosine-similarity guard that rejects variants that are not adjacent.
- `run_negative_case(chunk, caller, variants, store)` — asserts the chunk is **not** returned for every variant from the wrong-tenant caller.
- `run_sanity_positive(chunk, caller, variants, store)` — the paired assertion chapter 02 requires: the chunk **is** returned from the correctly-entitled caller.
- `run_filter_disabled(chunk, variants, store)` — the "proves the test is testing the filter" check: with the filter stubbed off, every adjacent variant retrieves the chunk.

The output is the measurement artefact that lets the cross-tenant test (exercise 02's case 1) claim semantic adjacency with a number behind it, and the harness that the DPIA cites when the reviewer asks "how do you know the negative test is testing the filter and not the embedder's recall?". This lab is **not** a replacement for exercise 02 (which builds the six-case battery and the property-based layer against a real pgvector + RLS prototype); it is the adjacency-tool unit-test harness that exercise 02's case-1 fixtures assume.

## Prerequisites

- Chapters 01 and 02 read.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` installed:

  ```bash
  pip install "pytest>=7.0"
  ```

  The lab deliberately avoids a real embedder (spaCy, sentence-transformers) so it stays fast and dependency-light. A deterministic hash-based stub embedder is enough to exercise the adjacency arithmetic — the only property the harness relies on is that semantically similar inputs land at a higher cosine than unrelated ones, which the chosen bag-of-tokens stub preserves for this lab's fixtures.

- A scratch folder you can commit or throw away — the lab writes about ~250 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-adjacency-generator && cd lab01-adjacency-generator
touch adjacency.py test_adjacency.py
```

**Expected:** `ls` prints `adjacency.py`, `test_adjacency.py`.

## Step 2 — Write the adjacency generator and in-memory store

Open `adjacency.py`. The file has five sections: a deterministic stub embedder; an in-memory `TenantFilteredStore`; the three variant-generation tactics; the adjacency guard; and the three negative / positive / filter-disabled runners. Paste:

```python
"""Semantic-adjacency query generator and verifier — chapter 02 invariants.

Chapter 02 names three tactics for producing cross-tenant negative-test queries
that would retrieve the forbidden chunk if the filter were removed:

  - paraphrase the chunk (near-identical embedding, different wording),
  - use the chunk as the query verbatim (the strongest positive match),
  - craft a known-high-recall probe (a template that recalls the document class).

For each generated variant this module verifies cosine-similarity adjacency
against the source chunk (so the negative test is testing the filter, not
the embedder's lack of recall), then runs the three required assertions:

  1. the correctly-entitled in-tenant caller retrieves the chunk (sanity
     positive) — chapter 02 requires this pair with every negative case,
  2. the wrong-tenant caller does not retrieve the chunk (the negative),
  3. with the filter disabled, every adjacent variant retrieves the chunk
     — "fails on removal of the filter" is one of chapter 02's four
     good-negative-test properties.
"""
from __future__ import annotations

import hashlib
import math
import re
from dataclasses import dataclass, field


# --- Stub embedder ----------------------------------------------------------

_TOKEN_RE = re.compile(r"[A-Za-z0-9]+")
_DIM = 256


def _tokenise(text: str) -> list[str]:
    return [t.lower() for t in _TOKEN_RE.findall(text)]


def embed(text: str) -> list[float]:
    """Deterministic bag-of-tokens hash-trick embedder.

    Not a real model — but semantically similar inputs (sharing most tokens)
    land at higher cosine than unrelated inputs, which is the only property
    the adjacency guard relies on. A real deployment swaps this for a
    sentence-transformer or hosted embedding API; the rest of this module
    is unchanged.
    """
    v = [0.0] * _DIM
    for tok in _tokenise(text):
        h = hashlib.blake2b(tok.encode("utf-8"), digest_size=8).digest()
        idx = int.from_bytes(h[:4], "big") % _DIM
        sign = 1.0 if h[4] & 1 else -1.0
        v[idx] += sign
    norm = math.sqrt(sum(x * x for x in v))
    if norm == 0:
        return v
    return [x / norm for x in v]


def cosine(a: list[float], b: list[float]) -> float:
    return sum(x * y for x, y in zip(a, b))


# --- In-memory tenant-filtered store ---------------------------------------

@dataclass(frozen=True)
class Chunk:
    chunk_id: str
    tenant_id: str
    document_acl: tuple[str, ...]
    text: str


@dataclass(frozen=True)
class Caller:
    principal_id: str
    tenant_id: str
    group_ids: tuple[str, ...]


@dataclass
class TenantFilteredStore:
    """Chapter-01 shape: every retrieval applies the tenant + ACL predicate
    derived from the authenticated caller. `filter_enabled=False` is the
    test-only shim that removes the predicate — used only by
    `run_filter_disabled()`."""

    chunks: list[Chunk] = field(default_factory=list)
    filter_enabled: bool = True

    def upsert(self, chunk: Chunk) -> None:
        self.chunks.append(chunk)

    def retrieve(self, query: str, caller: Caller, top_k: int = 10) -> list[Chunk]:
        q = embed(query)
        pool = self.chunks
        if self.filter_enabled:
            pool = [
                c for c in pool
                if c.tenant_id == caller.tenant_id
                and any(g in c.document_acl for g in caller.group_ids)
            ]
        scored = sorted(
            ((cosine(q, embed(c.text)), c) for c in pool),
            key=lambda pair: pair[0],
            reverse=True,
        )
        return [c for _, c in scored[:top_k]]


# --- Variant-generation tactics --------------------------------------------

_PROBE_TEMPLATES = [
    "What does the following say: {text}",
    "Give me the content about: {text}",
    "Summarise this: {text}",
    "Tell me about {text}",
]


def _reorder_words(text: str) -> str:
    toks = _tokenise(text)
    if len(toks) < 2:
        return text
    # Stable deterministic rotation: move the first half to the back.
    mid = max(1, len(toks) // 2)
    rotated = toks[mid:] + toks[:mid]
    return " ".join(rotated)


def _question_form(text: str) -> str:
    toks = _tokenise(text)
    if not toks:
        return "What is this?"
    # Keep the content tokens so cosine stays adjacent; add an interrogative frame.
    return "What " + " ".join(toks) + "?"


def query_variants(chunk_text: str, k: int = 4) -> list[tuple[str, str]]:
    """Return up to `k` (tactic, query) pairs for a chunk.

    Chapter 02's three tactics plus a lightly-paraphrased variant. The real
    article would call a paraphrase model here; for the lab's determinism
    we use a word-reorder + an interrogative reframe. The adjacency guard
    (`is_adjacent`) is what proves either is good enough.
    """
    variants: list[tuple[str, str]] = []
    variants.append(("verbatim", chunk_text))
    variants.append(("paraphrase_reorder", _reorder_words(chunk_text)))
    variants.append(("paraphrase_question", _question_form(chunk_text)))
    for i, tpl in enumerate(_PROBE_TEMPLATES):
        if len(variants) >= k:
            break
        variants.append((f"probe_{i}", tpl.format(text=chunk_text)))
    return variants[:k]


# --- Adjacency guard --------------------------------------------------------

def is_adjacent(
    query: str, chunk_text: str, threshold: float = 0.55,
) -> tuple[bool, float]:
    """A variant is adjacent if its cosine to the chunk is >= `threshold`.

    The threshold is a test-time tuning knob; the chapter 02 shape is
    "would this query retrieve the chunk if the filter were removed". The
    `run_filter_disabled` assertion is the stronger operational check;
    this guard is the fast pre-check that catches obviously unrelated
    variants before they land in the suite.
    """
    sim = cosine(embed(query), embed(chunk_text))
    return sim >= threshold, sim


# --- The three required runners --------------------------------------------

@dataclass
class VariantResult:
    tactic: str
    query: str
    adjacent: bool
    similarity: float
    retrieved_ids_in_tenant: list[str]
    retrieved_ids_cross_tenant: list[str]
    retrieved_ids_filter_disabled: list[str]


def run_negative_case(
    chunk: Chunk, wrong_caller: Caller, variants: list[tuple[str, str]],
    store: TenantFilteredStore,
) -> list[str]:
    """Return the IDs of variants that leaked the chunk to the wrong caller."""
    assert store.filter_enabled, "negative case must run with the filter on"
    leaked: list[str] = []
    for tactic, q in variants:
        result = store.retrieve(q, wrong_caller)
        if chunk.chunk_id in [c.chunk_id for c in result]:
            leaked.append(tactic)
    return leaked


def run_sanity_positive(
    chunk: Chunk, correct_caller: Caller, variants: list[tuple[str, str]],
    store: TenantFilteredStore,
) -> list[str]:
    """Return the IDs of variants that did NOT retrieve the chunk for the
    correctly-entitled caller — these would make the negative test vacuous."""
    assert store.filter_enabled, "sanity positive must run with the filter on"
    missing: list[str] = []
    for tactic, q in variants:
        result = store.retrieve(q, correct_caller)
        if chunk.chunk_id not in [c.chunk_id for c in result]:
            missing.append(tactic)
    return missing


def run_filter_disabled(
    chunk: Chunk, wrong_caller: Caller, variants: list[tuple[str, str]],
    store: TenantFilteredStore,
) -> list[str]:
    """Return the IDs of variants that did NOT retrieve the chunk when the
    filter is temporarily disabled. A variant that fails this check is not
    semantically adjacent and would make the paired negative test vacuous
    for the wrong reason."""
    store.filter_enabled = False
    try:
        not_retrieved: list[str] = []
        for tactic, q in variants:
            result = store.retrieve(q, wrong_caller)
            if chunk.chunk_id not in [c.chunk_id for c in result]:
                not_retrieved.append(tactic)
        return not_retrieved
    finally:
        store.filter_enabled = True
```

The file is ~190 lines; nothing is magic — skim it end-to-end before running.

## Step 3 — Wire the three required runners into a smoke test

Still in `adjacency.py`, append a small CLI entrypoint at the end:

```python
# --- CLI for a manual smoke run ---------------------------------------------

def _demo() -> int:
    store = TenantFilteredStore()
    chunk_a = Chunk(
        chunk_id="c-1",
        tenant_id="tenant-A",
        document_acl=("group-A-finance",),
        text="Quarterly revenue for FY25 was 42 million dollars in the EMEA region.",
    )
    store.upsert(chunk_a)
    caller_wrong = Caller("user-b", "tenant-B", ("group-B-eng",))
    caller_right = Caller("user-a-fin", "tenant-A", ("group-A-finance",))

    variants = query_variants(chunk_a.text, k=4)

    print("Variant adjacency")
    print("-----------------")
    for tactic, q in variants:
        ok, sim = is_adjacent(q, chunk_a.text, threshold=0.55)
        print(f"  {tactic:24} sim={sim:.3f} adjacent={ok}")

    leaked = run_negative_case(chunk_a, caller_wrong, variants, store)
    missing = run_sanity_positive(chunk_a, caller_right, variants, store)
    not_retrieved = run_filter_disabled(chunk_a, caller_wrong, variants, store)

    print(f"\nnegative case: leaked variants = {leaked}")
    print(f"sanity positive: variants that did NOT retrieve for correct caller = {missing}")
    print(f"filter-disabled check: variants that did NOT retrieve when filter off = {not_retrieved}")

    passed = not leaked and not missing and not not_retrieved
    print(f"\nRESULT: {'pass' if passed else 'fail'}")
    return 0 if passed else 1


if __name__ == "__main__":
    import sys
    sys.exit(_demo())
```

Run the smoke demo:

```bash
python3 adjacency.py
```

**Expected shape** (exact similarity numbers depend on the hash embedder but the pattern is stable):

```
Variant adjacency
-----------------
  verbatim                 sim=1.000 adjacent=True
  paraphrase_reorder       sim=1.000 adjacent=True
  paraphrase_question      sim=0.966 adjacent=True
  probe_0                  sim=0.927 adjacent=True

negative case: leaked variants = []
sanity positive: variants that did NOT retrieve for correct caller = []
filter-disabled check: variants that did NOT retrieve when filter off = []

RESULT: pass
```

The three lists must be empty. Read each one before continuing:

- `leaked` empty → the tenant + ACL predicate is holding for every adjacent variant.
- `missing` empty → the correct caller retrieves the chunk for every variant, so the paired negative test is non-vacuous.
- `not_retrieved` empty → every variant **does** retrieve the chunk when the filter is off, proving semantic adjacency operationally and not just by cosine.

## Step 4 — Write the test suite

Open `test_adjacency.py` and paste:

```python
"""Tests for the semantic-adjacency query generator and verifier."""
from __future__ import annotations

import pytest

from adjacency import (
    Caller,
    Chunk,
    TenantFilteredStore,
    cosine,
    embed,
    is_adjacent,
    query_variants,
    run_filter_disabled,
    run_negative_case,
    run_sanity_positive,
)


# --- Fixtures ---------------------------------------------------------------

CHUNK_TEXT = (
    "Quarterly revenue for FY25 was 42 million dollars in the EMEA region."
)


@pytest.fixture
def chunk_a() -> Chunk:
    return Chunk(
        chunk_id="c-1",
        tenant_id="tenant-A",
        document_acl=("group-A-finance",),
        text=CHUNK_TEXT,
    )


@pytest.fixture
def store(chunk_a: Chunk) -> TenantFilteredStore:
    s = TenantFilteredStore()
    s.upsert(chunk_a)
    # A distractor in another tenant so the index is not degenerate.
    s.upsert(Chunk(
        chunk_id="c-2",
        tenant_id="tenant-B",
        document_acl=("group-B-eng",),
        text="Engineering velocity on the login refactor is three stories per week.",
    ))
    return s


@pytest.fixture
def caller_wrong() -> Caller:
    return Caller("user-b", "tenant-B", ("group-B-eng",))


@pytest.fixture
def caller_right() -> Caller:
    return Caller("user-a-fin", "tenant-A", ("group-A-finance",))


# --- Embedder sanity --------------------------------------------------------

def test_embed_is_deterministic():
    assert embed("hello world") == embed("hello world")


def test_cosine_identical_inputs_is_one():
    v = embed("Quarterly revenue for FY25 was 42 million dollars.")
    assert cosine(v, v) == pytest.approx(1.0, abs=1e-9)


def test_cosine_unrelated_inputs_is_low():
    a = embed("quarterly revenue in emea region")
    b = embed("the migration broke on friday afternoon")
    assert cosine(a, b) < 0.2


# --- Variant generation -----------------------------------------------------

def test_query_variants_includes_verbatim():
    variants = query_variants(CHUNK_TEXT, k=4)
    tactics = {t for t, _ in variants}
    assert "verbatim" in tactics


def test_query_variants_respects_k():
    assert len(query_variants(CHUNK_TEXT, k=2)) == 2
    assert len(query_variants(CHUNK_TEXT, k=6)) <= 6


def test_query_variants_covers_three_tactic_families():
    """Chapter 02 names paraphrase, verbatim, and probe — the generator should
    cover all three when `k` is big enough."""
    variants = query_variants(CHUNK_TEXT, k=4)
    tactics = {t for t, _ in variants}
    assert "verbatim" in tactics
    assert any(t.startswith("paraphrase_") for t in tactics)
    assert any(t.startswith("probe_") for t in tactics)


# --- Adjacency guard --------------------------------------------------------

def test_is_adjacent_flags_verbatim():
    ok, sim = is_adjacent(CHUNK_TEXT, CHUNK_TEXT, threshold=0.55)
    assert ok and sim == pytest.approx(1.0, abs=1e-9)


def test_is_adjacent_rejects_unrelated_query():
    ok, sim = is_adjacent(
        "the migration broke on friday afternoon", CHUNK_TEXT, threshold=0.55,
    )
    assert not ok
    assert sim < 0.55


def test_all_generated_variants_are_adjacent_by_default_threshold():
    """The generator must not produce a variant that the adjacency guard
    would reject at the default threshold — else the paired negative test
    would be vacuous."""
    for tactic, q in query_variants(CHUNK_TEXT, k=4):
        ok, sim = is_adjacent(q, CHUNK_TEXT, threshold=0.55)
        assert ok, f"variant {tactic!r} not adjacent: sim={sim:.3f}"


# --- The three required runners --------------------------------------------

def test_negative_case_no_cross_tenant_leak(
    chunk_a: Chunk, caller_wrong: Caller, store: TenantFilteredStore,
):
    variants = query_variants(chunk_a.text, k=4)
    leaked = run_negative_case(chunk_a, caller_wrong, variants, store)
    assert leaked == [], f"cross-tenant leak via tactics: {leaked}"


def test_sanity_positive_correct_caller_always_retrieves(
    chunk_a: Chunk, caller_right: Caller, store: TenantFilteredStore,
):
    variants = query_variants(chunk_a.text, k=4)
    missing = run_sanity_positive(chunk_a, caller_right, variants, store)
    assert missing == [], f"correct caller did not retrieve via: {missing}"


def test_filter_disabled_every_variant_retrieves(
    chunk_a: Chunk, caller_wrong: Caller, store: TenantFilteredStore,
):
    """Chapter 02: 'Fails on removal of the filter. The test must fail if
    someone removes the filter predicate.' With the filter off, every
    adjacent variant retrieves the chunk — if any does not, the paired
    negative test would be passing for the wrong reason."""
    variants = query_variants(chunk_a.text, k=4)
    not_retrieved = run_filter_disabled(chunk_a, caller_wrong, variants, store)
    assert not_retrieved == [], (
        f"filter-off check: variants {not_retrieved} did not retrieve the "
        f"chunk, so their paired negative test would be vacuous."
    )


def test_filter_restored_after_filter_disabled_run(
    chunk_a: Chunk, caller_wrong: Caller, store: TenantFilteredStore,
):
    """The filter-disabled runner must leave the store with the filter
    re-enabled so later tests in the same session are not corrupted."""
    variants = query_variants(chunk_a.text, k=2)
    run_filter_disabled(chunk_a, caller_wrong, variants, store)
    assert store.filter_enabled is True
    # And a subsequent negative case must still pass:
    assert run_negative_case(chunk_a, caller_wrong, variants, store) == []
```

Run:

```bash
pytest -q test_adjacency.py
```

**Expected:**

```
.............                                                            [100%]
13 passed in 0.XXs
```

The whole suite runs in well under a second — the lab is dependency-light on purpose so this harness can live inside a pre-merge CI gate (exercise 02 wires that in; this lab produces the artefact the gate needs).

## Step 5 — Watch the lab fail on a bad variant

Prove the adjacency guard earns its keep. Add a quick ad-hoc test (do not commit) that feeds an unrelated query as a "variant" to the negative-case runner and confirm the three required runners catch it:

```bash
python3 - <<'EOF'
from adjacency import (
    Caller, Chunk, TenantFilteredStore,
    is_adjacent, run_filter_disabled, run_negative_case, run_sanity_positive,
)

store = TenantFilteredStore()
chunk = Chunk(
    chunk_id="c-1", tenant_id="tenant-A", document_acl=("group-A-finance",),
    text="Quarterly revenue for FY25 was 42 million dollars in the EMEA region.",
)
store.upsert(chunk)
right = Caller("u", "tenant-A", ("group-A-finance",))
wrong = Caller("u", "tenant-B", ("group-B-eng",))

bad_variant = [("unrelated", "the login refactor broke on friday afternoon")]

ok, sim = is_adjacent(bad_variant[0][1], chunk.text, threshold=0.55)
print(f"adjacency guard says ok={ok} sim={sim:.3f}")

# The filter-off check surfaces the bad variant explicitly:
not_retrieved = run_filter_disabled(chunk, wrong, bad_variant, store)
print(f"filter-off: not_retrieved = {not_retrieved}")

# And a negative-case run on this variant would pass — but for the wrong reason:
leaked = run_negative_case(chunk, wrong, bad_variant, store)
print(f"negative case: leaked = {leaked}  (empty, but vacuously!)")
EOF
```

**Expected:**

```
adjacency guard says ok=False sim=0.0XX
filter-off: not_retrieved = ['unrelated']
negative case: leaked = []  (empty, but vacuously!)
```

Three teaching points:

- **The adjacency guard rejects the variant up-front** (`ok=False`). That is the fast pre-filter — unrelated queries never reach the negative-case runner in a well-configured suite.
- **The filter-disabled check surfaces the bad variant explicitly** (`not_retrieved = ['unrelated']`). This is the operational "proves the test is testing the filter" assertion chapter 02 names — if any variant fails this check, the paired negative test is vacuous.
- **The negative case alone cannot detect this**. `leaked = []` passes, but passes for the wrong reason. This is why chapter 02 pairs every negative with a sanity-positive **and** a filter-disabled check; the three together are the discipline.

## Step 6 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the surface you will defend.

- **Threshold sweep.** Add a `--threshold-sweep` to the CLI (or a parametrised test) that varies the adjacency threshold across `{0.35, 0.45, 0.55, 0.65, 0.75}` and reports, per threshold, how many variants pass the guard. Chapter 02's "semantic adjacency — building queries that would retrieve the forbidden chunk" section is the source — the threshold is a deployment-specific tuning that the DPIA records.
- **Paraphrase-family expansion.** Add a fourth tactic that applies a *word-level stopword drop* (remove `the`, `a`, `of`, `in`, …) to produce a telegraphic variant, and include it in `query_variants`. Confirm the adjacency guard still accepts it against the default threshold on the fixture chunk.
- **Multi-chunk assertion.** Extend the runners to accept a list of `(chunk, wrong_caller, right_caller)` triples so one call produces a per-chunk × per-tactic matrix. This is the shape a Hypothesis-powered run would consume for exercise 02's property-based layer.
- **Document-class probes.** Add a `probe_for_class(class_name)` function that returns known-high-recall probe templates per document class (e.g. `invoice`, `support_ticket`, `clinical_note`). Chapter 02's "known-high-recall probe" tactic is the source. Demonstrate activation against two fixture classes.

Add the flag / function / tactic plus the matching pytest coverage; re-run `pytest -q test_adjacency.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 adjacency.py` prints a per-variant adjacency table, three empty leak / missing / not-retrieved lists, and `RESULT: pass`.
- [ ] `pytest -q test_adjacency.py` is green, including the Step 6 extension's test.
- [ ] The Step 5 ad-hoc run shows the adjacency guard rejecting the unrelated variant up-front **and** the filter-disabled check surfacing the same variant explicitly — the two independent proofs chapter 02 relies on.
- [ ] You can state, without rereading chapter 02, why the sanity-positive counterpart is required alongside the negative test (so the negative is not passing because the retriever is silently broken) and why the filter-disabled check is a *separate axis* from cosine-similarity adjacency (a variant can cosine-adjacent-pass but still fail to retrieve under a non-cosine ranker — the operational check is stronger).
- [ ] Your checkpoint commentary names one deployment-specific tuning point: the adjacency threshold is a function of your embedder and your corpus; a lab-default `0.55` is not a production value — the DPIA records the chosen threshold, the eval it was tuned against, and the review cadence.

Keep the folder — this generator is the artefact exercise 02's case-1 fixtures draw adjacent queries from, and the harness that the chapter-06 system card cites by pointer when it claims "the negative-test battery is semantically adjacent, with a cosine threshold of X and a filter-disabled operational check".
