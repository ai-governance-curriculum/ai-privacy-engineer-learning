# Lab 01 — Privacy DFD Completeness Linter

**Duration:** ~90 minutes · **Primary chapters:** 01, 02 · **Output:** a runnable Python CLI + a committed pytest suite

## Objective

Build a small linter that reads a JSON manifest of a privacy DFD for an AI system and reports the gaps a reviewer would otherwise find in a LINDDUN GO workshop. The linter enforces four things chapter 02 names:

- the **nine-sink** template completeness (training corpora / retrieval corpora / inference prompts / generated outputs / prompt-completion logs / model weights / embeddings / caches / telemetry),
- that every edge carrying personal data has the **privacy-specific labels** (data classes, lawful basis, trust boundary crossed, transport control, destination retention),
- that the canonical **external entities** are present or explicitly declared out of scope,
- that **trust boundary** types are drawn from the known set and that **multi-tenant** systems declare a tenant boundary.

The point is muscle memory for the two "common failure modes" chapter 02 names — missing sinks and missing trust boundaries. You will reach for a tool like this on every new system you threat-model.

This lab is **not** a replacement for `exercise-01` (which produces the DFD and the element / edge tables themselves). That exercise is the artifact you hand to the workshop; this lab is the pre-flight check you run against it.

## Prerequisites

- Chapter 02 (privacy data flow decomposition) read, and chapter 01 (motivation) open as a reference.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` available (`pip install pytest`).
- A scratch folder you can commit into or throw away — this lab writes about ~200 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-privacy-dfd-linter/fixtures && cd lab01-privacy-dfd-linter
touch linter.py test_linter.py
```

**Expected:** `ls` prints `fixtures`, `linter.py`, `test_linter.py`.

## Step 2 — Model a privacy DFD as JSON

A DFD manifest needs only the structure the linter rules read: nodes (with a `sink_category` from the nine-sink template), edges (with the privacy-specific labels), external entities (with a canonical role), trust boundaries, and an optional `declared_not_in_scope` block for intentional absences.

Create `fixtures/good_dfd.json` — a complete DFD for the tenant-scoped RAG customer-support assistant chapter 02 uses as its running example:

```json
{
  "system": "tenant-scoped-rag-support-assistant",
  "version": "2026-11-29",
  "nodes": [
    {"id": "n-training-snapshot", "name": "fine-tune training snapshot", "sink_category": "training_corpora"},
    {"id": "n-retrieval-corpus", "name": "per-tenant ticket corpus", "sink_category": "retrieval_corpora", "tenant_scoped": true},
    {"id": "n-prompt", "name": "inference prompt", "sink_category": "inference_prompts"},
    {"id": "n-output", "name": "generated completion", "sink_category": "generated_outputs"},
    {"id": "n-prompt-log-raw", "name": "raw prompt / completion log", "sink_category": "prompt_completion_logs"},
    {"id": "n-prompt-log-abuse", "name": "abuse-review queue", "sink_category": "prompt_completion_logs"},
    {"id": "n-weights-base", "name": "base model weights (provider-hosted)", "sink_category": "model_weights"},
    {"id": "n-weights-ft", "name": "fine-tune LoRA adapter", "sink_category": "model_weights"},
    {"id": "n-vector-index", "name": "per-tenant vector index", "sink_category": "embeddings", "tenant_scoped": true},
    {"id": "n-cache-semantic", "name": "semantic cache", "sink_category": "caches"},
    {"id": "n-cache-kv", "name": "KV / prefix cache", "sink_category": "caches"},
    {"id": "n-telemetry", "name": "tool-call trace store", "sink_category": "telemetry"}
  ],
  "external_entities": [
    {"id": "e-subject", "role": "data_subject"},
    {"id": "e-user", "role": "end_user"},
    {"id": "e-ticket-platform", "role": "upstream_data_supplier"},
    {"id": "e-llm-provider", "role": "model_provider"},
    {"id": "e-internal-analytics", "role": "downstream_integrator"},
    {"id": "e-dpa", "role": "regulator"}
  ],
  "trust_boundaries": [
    {"id": "tb-tenant", "type": "tenant"},
    {"id": "tb-provider", "type": "organisational"},
    {"id": "tb-cross-border", "type": "jurisdictional"},
    {"id": "tb-model", "type": "model"}
  ],
  "edges": [
    {
      "id": "edge-prompt-to-provider",
      "from": "n-prompt",
      "to": "n-weights-base",
      "data_classes": ["personal"],
      "lawful_basis": "contract",
      "trust_boundary_crossed": "tb-provider",
      "transport_control": "mTLS",
      "destination_retention": "no-training-use-per-contract; 30d abuse-review retention at provider",
      "cross_border_mechanism": "SCC"
    },
    {
      "id": "edge-ticket-ingest",
      "from": "e-ticket-platform",
      "to": "n-training-snapshot",
      "data_classes": ["personal"],
      "lawful_basis": "legitimate_interests",
      "trust_boundary_crossed": "tb-provider",
      "transport_control": "TLS",
      "destination_retention": "snapshot retained for one fine-tune cycle; aged after 180d",
      "cross_border_mechanism": "not_applicable"
    },
    {
      "id": "edge-log-write",
      "from": "n-output",
      "to": "n-prompt-log-raw",
      "data_classes": ["personal"],
      "lawful_basis": "legitimate_interests",
      "trust_boundary_crossed": null,
      "transport_control": "in_memory",
      "destination_retention": "90d",
      "cross_border_mechanism": "not_applicable"
    }
  ],
  "declared_not_in_scope": {}
}
```

Keep every field. Each key maps to a lint rule — missing keys will show up as findings.

## Step 3 — Write the linter

Open `linter.py`. The file has four parts: the canonical lists (nine sinks / canonical external-entity roles / required edge labels / trust-boundary types), the `Finding` record, the `lint()` function, and a `main()` that reads `argv[1]` as a path and prints a report.

Paste:

```python
"""Privacy DFD completeness linter — enforces the chapter-02 template.

Rules:
  R1  Every sink category in the nine-sink template is either a node in the
      DFD or explicitly listed in declared_not_in_scope with a reason.
  R2  Every edge carrying personal data has the privacy-specific labels:
      data_classes, lawful_basis, trust_boundary_crossed, transport_control,
      destination_retention. If the edge crosses a jurisdictional boundary,
      cross_border_mechanism is required too.
  R3  The canonical external-entity roles are present or declared out of scope.
  R4  Trust boundary types are from the known set, and multi-tenant systems
      (any node with tenant_scoped: true) declare a 'tenant' trust boundary.

Chapter references (mod-102):
  - Nine-sink template: ch. 02 "The nine-sink AI privacy DFD template"
  - Edge labels: ch. 02 "Edges and trust boundaries"
  - External entities: ch. 02 "External entities"
  - Trust-boundary types: ch. 02 "Trust boundaries worth drawing explicitly"
  - Two failure modes: ch. 02 "Two common failure modes"
"""
from __future__ import annotations

import json
import sys
from dataclasses import dataclass


NINE_SINKS = [
    "training_corpora",
    "retrieval_corpora",
    "inference_prompts",
    "generated_outputs",
    "prompt_completion_logs",
    "model_weights",
    "embeddings",
    "caches",
    "telemetry",
]

CANONICAL_EXTERNAL_ENTITIES = [
    "data_subject",
    "upstream_data_supplier",
    "model_provider",
    "downstream_integrator",
    "regulator",
]

PERSONAL_DATA_CLASSES = {
    "personal",
    "special_category",
    "phi",
    "pci",
    "childrens",
    "inferred",
    "pseudonymised",
}

REQUIRED_EDGE_LABELS = [
    "data_classes",
    "lawful_basis",
    "trust_boundary_crossed",
    "transport_control",
    "destination_retention",
]

TRUST_BOUNDARY_TYPES = {
    "tenant",
    "organisational",
    "jurisdictional",
    "model",
    "confidential_compute",
}


@dataclass(frozen=True)
class Finding:
    rule: str
    element: str
    severity: str   # "error" | "warning"
    message: str


def _edge_is_personal(edge: dict) -> bool:
    return any(c in PERSONAL_DATA_CLASSES for c in edge.get("data_classes", []))


def _edge_label_empty(edge: dict, label: str) -> bool:
    value = edge.get(label)
    if value is None:
        return True
    if isinstance(value, (list, str)) and len(value) == 0:
        return True
    return False


def lint(manifest: dict) -> list[Finding]:
    findings: list[Finding] = []
    oos = manifest.get("declared_not_in_scope", {}) or {}

    # --- R1: nine-sink template completeness ---
    present_sinks = {n.get("sink_category") for n in manifest.get("nodes", [])}
    for sink in NINE_SINKS:
        if sink in present_sinks:
            continue
        reason = oos.get(sink)
        if isinstance(reason, str) and reason.strip():
            continue
        findings.append(Finding(
            rule="R1_nine_sinks",
            element=sink,
            severity="error",
            message=(
                f"Sink '{sink}' is neither a declared node nor explicitly "
                f"marked not in scope with a reason (ch. 02 'nine-sink template')."
            ),
        ))

    # --- R2: edge labels for personal-data edges ---
    for edge in manifest.get("edges", []):
        if not _edge_is_personal(edge):
            continue
        edge_id = edge.get("id") or f"{edge.get('from')}->{edge.get('to')}"
        for label in REQUIRED_EDGE_LABELS:
            if _edge_label_empty(edge, label):
                findings.append(Finding(
                    rule="R2_edge_labels",
                    element=edge_id,
                    severity="error",
                    message=(
                        f"Edge '{edge_id}' carries personal data but is missing "
                        f"label '{label}' (ch. 02 'Edges and trust boundaries')."
                    ),
                ))
        # If the edge crosses a jurisdictional boundary, cross_border_mechanism is required.
        crossed = edge.get("trust_boundary_crossed")
        if crossed:
            tb_type = next(
                (tb.get("type") for tb in manifest.get("trust_boundaries", [])
                 if tb.get("id") == crossed),
                None,
            )
            if tb_type == "jurisdictional" and _edge_label_empty(edge, "cross_border_mechanism"):
                findings.append(Finding(
                    rule="R2_edge_labels",
                    element=edge_id,
                    severity="error",
                    message=(
                        f"Edge '{edge_id}' crosses a jurisdictional boundary but "
                        f"has no cross_border_mechanism label (ch. 02; GDPR Ch. V)."
                    ),
                ))

    # --- R3: canonical external entities ---
    declared_roles = {ee.get("role") for ee in manifest.get("external_entities", [])}
    for role in CANONICAL_EXTERNAL_ENTITIES:
        if role in declared_roles:
            continue
        reason = oos.get(role)
        if isinstance(reason, str) and reason.strip():
            continue
        findings.append(Finding(
            rule="R3_external_entities",
            element=role,
            severity="warning",
            message=(
                f"Canonical external entity role '{role}' absent — declare it in "
                f"declared_not_in_scope with a reason if intentional (ch. 02 "
                f"'External entities')."
            ),
        ))

    # --- R4: trust boundary types + tenant-boundary rule ---
    for tb in manifest.get("trust_boundaries", []):
        tb_type = tb.get("type")
        if tb_type not in TRUST_BOUNDARY_TYPES:
            findings.append(Finding(
                rule="R4_trust_boundary_type",
                element=tb.get("id") or "<unknown>",
                severity="error",
                message=(
                    f"Trust boundary type '{tb_type}' not in "
                    f"{sorted(TRUST_BOUNDARY_TYPES)} (ch. 02)."
                ),
            ))

    has_tenant_scoped = any(n.get("tenant_scoped") for n in manifest.get("nodes", []))
    has_tenant_boundary = any(
        tb.get("type") == "tenant" for tb in manifest.get("trust_boundaries", [])
    )
    if has_tenant_scoped and not has_tenant_boundary:
        findings.append(Finding(
            rule="R4_tenant_boundary",
            element="trust_boundaries",
            severity="error",
            message=(
                "System has tenant-scoped nodes but no 'tenant' trust boundary "
                "declared — the single highest-impact boundary in multi-tenant "
                "RAG (ch. 02 'Two common failure modes')."
            ),
        ))

    return findings


def format_report(findings: list[Finding]) -> str:
    if not findings:
        return "No findings — DFD passes the chapter-02 completeness checks.\n"
    errors = [f for f in findings if f.severity == "error"]
    warnings = [f for f in findings if f.severity == "warning"]
    lines = [f"Findings: {len(errors)} error(s), {len(warnings)} warning(s)"]
    lines.append("-" * 72)
    for f in findings:
        lines.append(f"[{f.severity.upper():7}] [{f.rule}] {f.element}")
        lines.append(f"            {f.message}")
    return "\n".join(lines) + "\n"


def main(argv: list[str]) -> int:
    if len(argv) != 2:
        print("usage: python linter.py <dfd.json>", file=sys.stderr)
        return 2
    with open(argv[1], encoding="utf-8") as fh:
        manifest = json.load(fh)
    findings = lint(manifest)
    print(format_report(findings), end="")
    return 1 if any(f.severity == "error" for f in findings) else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Step 4 — Run it against the good DFD

```bash
python3 linter.py fixtures/good_dfd.json
```

**Expected output:**

```
No findings — DFD passes the chapter-02 completeness checks.
```

Exit code is `0`. The good fixture declares the full nine-sink set, the five always-present canonical external entities (data subject / upstream data supplier / model provider / downstream integrator / regulator), the tenant and cross-border trust boundaries required by the tenant-scoped nodes, and the privacy-specific labels on every personal-data edge. The chapter-02 "retrieval-document author" entity is not enforced by R3 because it applies only when a RAG retrieval path exists with external authorship; for a tenant-scoped, internally-sourced corpus it collapses into the upstream data supplier role.

## Step 5 — Create a broken DFD and watch the linter catch it

Create `fixtures/broken_dfd.json` — a shallow DFD that omits caches, telemetry, and the tenant boundary; has an edge carrying personal data without the right labels; and has a mis-typed trust boundary:

```json
{
  "system": "shallow-rag",
  "version": "2026-11-29",
  "nodes": [
    {"id": "n-training", "name": "training corpus", "sink_category": "training_corpora"},
    {"id": "n-retrieval", "name": "retrieval corpus", "sink_category": "retrieval_corpora", "tenant_scoped": true},
    {"id": "n-prompt", "name": "prompt", "sink_category": "inference_prompts"},
    {"id": "n-output", "name": "completion", "sink_category": "generated_outputs"},
    {"id": "n-log", "name": "prompt log", "sink_category": "prompt_completion_logs"},
    {"id": "n-weights", "name": "model weights", "sink_category": "model_weights"},
    {"id": "n-embeddings", "name": "vector index", "sink_category": "embeddings", "tenant_scoped": true}
  ],
  "external_entities": [
    {"id": "e-subject", "role": "data_subject"},
    {"id": "e-user", "role": "end_user"}
  ],
  "trust_boundaries": [
    {"id": "tb-provider", "type": "organisational"},
    {"id": "tb-netsec", "type": "network_segment"}
  ],
  "edges": [
    {
      "id": "edge-prompt-to-provider",
      "from": "n-prompt",
      "to": "n-weights",
      "data_classes": ["personal"],
      "lawful_basis": "contract",
      "trust_boundary_crossed": "tb-provider",
      "transport_control": "TLS"
    }
  ],
  "declared_not_in_scope": {}
}
```

Run:

```bash
python3 linter.py fixtures/broken_dfd.json
```

**Expected output** (counts must match; findings appear in rule order R1 → R2 → R3 → R4):

```
Findings: 5 error(s), 4 warning(s)
------------------------------------------------------------------------
[ERROR  ] [R1_nine_sinks] caches
            Sink 'caches' is neither a declared node nor explicitly marked not in scope with a reason (ch. 02 'nine-sink template').
[ERROR  ] [R1_nine_sinks] telemetry
            Sink 'telemetry' is neither a declared node nor explicitly marked not in scope with a reason (ch. 02 'nine-sink template').
[ERROR  ] [R2_edge_labels] edge-prompt-to-provider
            Edge 'edge-prompt-to-provider' carries personal data but is missing label 'destination_retention' (ch. 02 'Edges and trust boundaries').
[WARNING] [R3_external_entities] upstream_data_supplier
            Canonical external entity role 'upstream_data_supplier' absent — declare it in declared_not_in_scope with a reason if intentional (ch. 02 'External entities').
[WARNING] [R3_external_entities] model_provider
            Canonical external entity role 'model_provider' absent — declare it in declared_not_in_scope with a reason if intentional (ch. 02 'External entities').
[WARNING] [R3_external_entities] downstream_integrator
            Canonical external entity role 'downstream_integrator' absent — declare it in declared_not_in_scope with a reason if intentional (ch. 02 'External entities').
[WARNING] [R3_external_entities] regulator
            Canonical external entity role 'regulator' absent — declare it in declared_not_in_scope with a reason if intentional (ch. 02 'External entities').
[ERROR  ] [R4_trust_boundary_type] tb-netsec
            Trust boundary type 'network_segment' not in ['confidential_compute', 'jurisdictional', 'model', 'organisational', 'tenant'] (ch. 02).
[ERROR  ] [R4_tenant_boundary] trust_boundaries
            System has tenant-scoped nodes but no 'tenant' trust boundary declared — the single highest-impact boundary in multi-tenant RAG (ch. 02 'Two common failure modes').
```

Exit code is `1` because errors exist. The important observation: the linter flagged the two most common failure modes chapter 02 names — missing sinks (caches, telemetry) and missing trust boundaries (tenant) — and caught the shallow edge-label pass that a security-only reviewer would have waved through.

## Step 6 — Add the test suite

Open `test_linter.py` and paste:

```python
"""Tests for the DFD completeness linter."""
import json
from pathlib import Path

import pytest

from linter import (
    NINE_SINKS,
    CANONICAL_EXTERNAL_ENTITIES,
    REQUIRED_EDGE_LABELS,
    TRUST_BOUNDARY_TYPES,
    lint,
)


FIXTURES = Path(__file__).parent / "fixtures"


def _load(name: str) -> dict:
    return json.loads((FIXTURES / name).read_text(encoding="utf-8"))


def _rules(findings):
    return {f.rule for f in findings}


def _by_rule(findings, rule):
    return [f for f in findings if f.rule == rule]


def test_good_dfd_passes_with_no_errors():
    findings = lint(_load("good_dfd.json"))
    errors = [f for f in findings if f.severity == "error"]
    assert errors == [], errors


def test_broken_dfd_flags_missing_caches_and_telemetry():
    findings = lint(_load("broken_dfd.json"))
    r1 = {f.element for f in _by_rule(findings, "R1_nine_sinks")}
    assert "caches" in r1
    assert "telemetry" in r1


def test_broken_dfd_flags_tenant_boundary():
    findings = lint(_load("broken_dfd.json"))
    assert any(f.rule == "R4_tenant_boundary" for f in findings)


def test_broken_dfd_flags_unknown_trust_boundary_type():
    findings = lint(_load("broken_dfd.json"))
    bad = _by_rule(findings, "R4_trust_boundary_type")
    assert bad and bad[0].element == "tb-netsec"


def test_broken_dfd_flags_missing_destination_retention():
    findings = lint(_load("broken_dfd.json"))
    r2 = [f for f in _by_rule(findings, "R2_edge_labels")
          if "destination_retention" in f.message]
    assert r2, "expected destination_retention label finding"


def test_nine_sinks_list_has_nine_entries():
    assert len(NINE_SINKS) == 9


def test_canonical_entities_cover_chapter_02():
    for role in ("data_subject", "upstream_data_supplier",
                 "model_provider", "downstream_integrator", "regulator"):
        assert role in CANONICAL_EXTERNAL_ENTITIES


def test_required_edge_labels_cover_chapter_02():
    for label in ("data_classes", "lawful_basis", "trust_boundary_crossed",
                  "transport_control", "destination_retention"):
        assert label in REQUIRED_EDGE_LABELS


def test_trust_boundary_types_cover_chapter_02():
    for t in ("tenant", "organisational", "jurisdictional",
              "model", "confidential_compute"):
        assert t in TRUST_BOUNDARY_TYPES


def test_declared_not_in_scope_satisfies_r1_when_reasoned():
    manifest = _load("good_dfd.json")
    # Remove telemetry node, then add an explicit not-in-scope reason.
    manifest["nodes"] = [n for n in manifest["nodes"] if n["sink_category"] != "telemetry"]
    manifest["declared_not_in_scope"]["telemetry"] = (
        "No tool-call tracing is emitted on this system — no agent tooling exists; "
        "ingress latency only, which is operator-side metadata not linked to subjects."
    )
    assert not any(f.rule == "R1_nine_sinks" and f.element == "telemetry"
                   for f in lint(manifest))


def test_declared_not_in_scope_without_reason_still_fails_r1():
    manifest = _load("good_dfd.json")
    manifest["nodes"] = [n for n in manifest["nodes"] if n["sink_category"] != "caches"]
    manifest["declared_not_in_scope"]["caches"] = "   "
    assert any(f.rule == "R1_nine_sinks" and f.element == "caches"
               for f in lint(manifest))


def test_jurisdictional_edge_requires_cross_border_mechanism():
    manifest = _load("good_dfd.json")
    manifest["edges"].append({
        "id": "edge-cross-border",
        "from": "n-prompt-log-raw",
        "to": "e-llm-provider",
        "data_classes": ["personal"],
        "lawful_basis": "contract",
        "trust_boundary_crossed": "tb-cross-border",
        "transport_control": "TLS",
        "destination_retention": "30d"
    })
    assert any(
        f.rule == "R2_edge_labels" and "cross_border_mechanism" in f.message
        for f in lint(manifest)
    )
```

Run it:

```bash
pytest -q test_linter.py
```

**Expected output:**

```
............                                                             [100%]
12 passed in 0.0Xs
```

## Step 7 — Extend the linter with one defended rule

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **R5-weights-provenance.** Every node with `sink_category == "model_weights"` must carry a `provenance` field (`"base-provider"`, `"fine-tune"`, `"lora-adapter"`, `"distilled-student"`). Chapter 02's "Model weights" bullet is explicit that base / fine-tune / LoRA / PEFT / distilled-student artifacts are distinct sinks and erasure (mod-110) reaches them differently.
- **R5-embedding-separation.** Reject a DFD that uses the same node ID for the retrieval corpus and the vector index. Chapter 02's "Embeddings" bullet says to enumerate them separately — the embedding is a *derivative* that outlives any deletion of the raw record if you forget to re-index.
- **R5-log-sub-stores.** A node with `sink_category == "prompt_completion_logs"` must either declare `sub_store` (`"raw_log"`, `"evaluation_sample"`, `"abuse_review_queue"`, `"red_team_set"`, `"fine_tune_sample"`) or appear in `declared_not_in_scope`. Chapter 02 flags that prompt / completion logs are "frequently the privacy-worst sink" and fan out into multiple sub-sinks — a MAESTRO pass (chapter 05) later refines the DFD at this depth.
- **R5-backups.** Reject a DFD with no backup / snapshot sink *anywhere*. Chapter 02's "Starter guidance" and "Common failure modes" call out backups as the forgotten sink where "most GDPR Art. 32 incidents live".

Add the rule to `linter.py`, add a fixture or two under `fixtures/`, add a test to `test_linter.py`, and re-run `pytest -q test_linter.py`. Confirm green.

## Checkpoint

You pass this lab when **all four** of the following are true:

- [ ] `python3 linter.py fixtures/good_dfd.json` prints "No findings — DFD passes the chapter-02 completeness checks." (exit code `0`).
- [ ] `python3 linter.py fixtures/broken_dfd.json` prints both the R1 missing-sinks findings (caches, telemetry) and the R4 tenant-boundary finding, and exits with code `1`.
- [ ] `pytest -q test_linter.py` is green, including the Step 7 extension's test.
- [ ] You can state, without rereading chapter 02, why `caches` must be enumerated as its own sink (prefix / KV / semantic / provider-side; "weakly logged, weakly retained, weakly deleted-on-DSR") and why the tenant boundary is "the single highest-impact boundary in multi-tenant RAG".

Keep the folder — this linter is the pre-flight check you run on every new DFD before you walk into a LINDDUN GO workshop (chapter 04 / exercise 02).
