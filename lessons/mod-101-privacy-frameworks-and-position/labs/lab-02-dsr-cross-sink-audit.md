# Lab 02 — Cross-Sink DSR Audit for an AI System

**Duration:** ~90 minutes · **Primary chapters:** 01, 02 (Art. 17), 03 (Art. 72), 05 (HIPAA access), 06 (LGPD / PIPEDA / PIPL), 07 (NIST PF / 27701) · **Output:** a runnable Python audit tool + a deletion-attestation stub + a pytest suite

## Objective

Build the small tool chapter 02's Art. 17 section describes in prose: given a subject ID, enumerate the AI-system sinks their personal data touches, emit the per-sink erasure runbook, stub the deletion-attestation record, and name the weights-level decision you cannot close in this lab. The point is to feel — in code — why Art. 17 is cheap in an application DB and expensive-to-impossible in model weights, and to see the shape the Art. 72 privacy-monitoring interface uses when it reports DSR volume and resolution-time per sink.

This lab is **not** a replacement for `exercise-01`'s obligation / control / test / evidence table. The table is the DPIA shape; this lab is the muscle memory behind one row of it.

## Prerequisites

- Chapter 02's Art. 17 section and chapter 03's Art. 72 section read; chapter 01's Example 2 ("GDPR Art. 17 — Right to Erasure") open as a reference while you work.
- Python 3.10+ with `pytest` available.
- Lab 01 finished is useful but not required.

## Step 1 — Lay out the project and the fake AI system

```bash
mkdir -p lab02-dsr-cross-sink && cd lab02-dsr-cross-sink
mkdir -p fixtures
touch audit.py test_audit.py
```

In `fixtures/` we'll keep a shrunken stand-in for the sinks chapter 02 names. Create six files:

`fixtures/app_db.json`:

```json
{
  "users": [
    {"subject_id": "u-001", "name": "A. Example", "email": "a@example.com"},
    {"subject_id": "u-002", "name": "B. Example", "email": "b@example.com"},
    {"subject_id": "u-003", "name": "C. Example", "email": "c@example.com"}
  ]
}
```

`fixtures/object_store.json` (blobs keyed by subject):

```json
{
  "blobs": [
    {"key": "attachments/u-001/scan.pdf", "subject_id": "u-001"},
    {"key": "attachments/u-002/scan.pdf", "subject_id": "u-002"}
  ]
}
```

`fixtures/prompt_logs.jsonl` (one entry per line — the sink chapter 02 flags for default-off / redaction):

```jsonl
{"ts": "2026-11-01T10:00:00Z", "subject_id": "u-001", "prompt": "<redacted>", "completion": "<redacted>"}
{"ts": "2026-11-01T10:01:00Z", "subject_id": "u-003", "prompt": "<redacted>", "completion": "<redacted>"}
```

`fixtures/retrieval_index.json`:

```json
{
  "documents": [
    {"doc_id": "d-010", "subject_id": "u-001", "embedding_version": "v3"},
    {"doc_id": "d-011", "subject_id": "u-002", "embedding_version": "v3"}
  ]
}
```

`fixtures/backups.json` (the retention tail chapter 02 names):

```json
{
  "snapshots": [
    {"snap_id": "s-2026-10-01", "contains_subjects": ["u-001", "u-002", "u-003"]},
    {"snap_id": "s-2026-11-01", "contains_subjects": ["u-001", "u-003"]}
  ]
}
```

`fixtures/training_lineage.yaml`:

```yaml
model_versions:
  - version: "v2.3.0"
    trained_on_subject_ids: ["u-001", "u-002"]
    weights_sink: "s3://models/v2.3.0/weights.safetensors"
    lora_adapters: ["s3://models/v2.3.0/support-lora.safetensors"]
    status: "retired"
  - version: "v2.4.0"
    trained_on_subject_ids: ["u-001", "u-003"]
    weights_sink: "s3://models/v2.4.0/weights.safetensors"
    lora_adapters: ["s3://models/v2.4.0/support-lora.safetensors"]
    status: "serving"
```

(If your editor complains about the `.jsonl` extension, just use `.txt`. We parse by line, not by extension.)

## Step 2 — Model the audit

The audit emits one record per (sink, subject) presence, each tagged with the erasure action and its cost class per chapter 02. Open `audit.py` and paste:

```python
"""Cross-sink DSR audit for an AI system.

Reads fake fixtures for the six sinks chapter 02 names (app DB, object
store, prompt logs, retrieval index, backups, training lineage / model
weights + LoRA deltas) and emits:

  - per-sink presence of the subject,
  - the erasure action per sink,
  - the cost class per chapter 02 (cheap / medium / hard / very-hard),
  - a deletion-attestation stub,
  - the explicit unresolved items (weights-level unlearning decision).

Use with: python audit.py <subject_id>
"""
from __future__ import annotations

import json
import sys
from dataclasses import dataclass, asdict
from pathlib import Path


FIXTURES = Path(__file__).parent / "fixtures"


@dataclass
class SinkFinding:
    sink: str                 # app_db / object_store / prompt_logs / retrieval_index / backups / weights
    present: bool
    details: str
    erasure_action: str
    cost_class: str           # chapter 02: cheap / medium / hard / very-hard
    attestation_required: bool


def _load_json(name: str) -> dict:
    return json.loads((FIXTURES / name).read_text(encoding="utf-8"))


def _load_jsonl(name: str) -> list[dict]:
    return [
        json.loads(line)
        for line in (FIXTURES / name).read_text(encoding="utf-8").splitlines()
        if line.strip()
    ]


def _load_yaml_lineage() -> dict:
    # We dodge the PyYAML dependency for lab portability — the lineage file is
    # a controlled shape, so we parse it by convention.
    text = (FIXTURES / "training_lineage.yaml").read_text(encoding="utf-8")
    versions: list[dict] = []
    current: dict | None = None
    for raw in text.splitlines():
        line = raw.rstrip()
        if not line or line.lstrip().startswith("#"):
            continue
        if line.startswith("model_versions:"):
            continue
        if line.startswith("  - version:"):
            if current:
                versions.append(current)
            current = {"version": line.split(":", 1)[1].strip().strip('"')}
        elif current is not None and line.startswith("    trained_on_subject_ids:"):
            raw_ids = line.split(":", 1)[1].strip()
            current["trained_on_subject_ids"] = json.loads(raw_ids)
        elif current is not None and line.startswith("    weights_sink:"):
            current["weights_sink"] = line.split(":", 1)[1].strip().strip('"')
        elif current is not None and line.startswith("    lora_adapters:"):
            raw_ids = line.split(":", 1)[1].strip()
            current["lora_adapters"] = json.loads(raw_ids)
        elif current is not None and line.startswith("    status:"):
            current["status"] = line.split(":", 1)[1].strip().strip('"')
    if current:
        versions.append(current)
    return {"model_versions": versions}


def audit(subject_id: str) -> list[SinkFinding]:
    findings: list[SinkFinding] = []

    # 1. App DB — cheap (chapter 02).
    db = _load_json("app_db.json")
    user_row = next((u for u in db["users"] if u["subject_id"] == subject_id), None)
    findings.append(SinkFinding(
        sink="app_db",
        present=user_row is not None,
        details=f"user row: {user_row}" if user_row else "no row",
        erasure_action="DELETE WHERE subject_id = ?",
        cost_class="cheap",
        attestation_required=False,
    ))

    # 2. Object store — cheap (per-subject key prefix).
    blobs = _load_json("object_store.json")["blobs"]
    matches = [b["key"] for b in blobs if b["subject_id"] == subject_id]
    findings.append(SinkFinding(
        sink="object_store",
        present=bool(matches),
        details=f"keys: {matches}" if matches else "no keys",
        erasure_action="DELETE object_store keys",
        cost_class="cheap",
        attestation_required=False,
    ))

    # 3. Prompt / completion logs — medium (chapter 02: redact or expire).
    log_rows = [r for r in _load_jsonl("prompt_logs.jsonl") if r["subject_id"] == subject_id]
    findings.append(SinkFinding(
        sink="prompt_logs",
        present=bool(log_rows),
        details=f"{len(log_rows)} row(s)",
        erasure_action="redact or expire log rows + confirm retention job",
        cost_class="medium",
        attestation_required=False,
    ))

    # 4. Retrieval index + embeddings — medium (chapter 02: re-index on erasure).
    docs = [d for d in _load_json("retrieval_index.json")["documents"]
            if d["subject_id"] == subject_id]
    findings.append(SinkFinding(
        sink="retrieval_index",
        present=bool(docs),
        details=f"doc_ids: {[d['doc_id'] for d in docs]}" if docs else "no docs",
        erasure_action="drop docs + re-index embeddings; confirm prior-version eviction",
        cost_class="medium",
        attestation_required=False,
    ))

    # 5. Backups / snapshots — medium (retention tail).
    snaps = [s for s in _load_json("backups.json")["snapshots"]
             if subject_id in s["contains_subjects"]]
    findings.append(SinkFinding(
        sink="backups",
        present=bool(snaps),
        details=f"snap_ids: {[s['snap_id'] for s in snaps]}" if snaps else "no snaps",
        erasure_action="mark for crypto-shred on next backup rotation; document retention tail",
        cost_class="medium",
        attestation_required=True,  # often a processor; attestation lives with the backup service
    ))

    # 6. Model weights + LoRA deltas — HARD / VERY-HARD (chapter 02).
    for mv in _load_yaml_lineage()["model_versions"]:
        in_training = subject_id in mv["trained_on_subject_ids"]
        findings.append(SinkFinding(
            sink=f"model_weights::{mv['version']}",
            present=in_training,
            details=(
                f"status={mv['status']}, weights={mv['weights_sink']}, "
                f"lora={mv['lora_adapters']}"
            ),
            erasure_action=(
                "UNRESOLVED IN THIS LAB — unlearning decision tree per mod-110: "
                "(1) is this version still in use? (2) SISA / approximate / LLM-unlearning / "
                "retrain-from-trimmed-corpus? (3) residual-MIA verification. "
                "If retired, document retention-of-weights policy; if serving, escalate."
            ),
            cost_class="very-hard" if mv["status"] == "serving" else "hard",
            attestation_required=False,  # internal; attestation unit is the unlearning decision record
        ))

    return findings


def attestation_stub(subject_id: str, findings: list[SinkFinding]) -> dict:
    """Shape of the deletion-attestation record filed into the DSR audit trail
    (chapter 02 'Evidence'). Processor chains add their own attestation rows."""
    return {
        "subject_id": subject_id,
        "intake_source": "DSR portal / email / API",
        "clock": "GDPR Art. 12(3) — one month, extendable by two further months with reason",
        "sinks": [asdict(f) for f in findings],
        "unresolved_requires_unlearning_decision": [
            f.sink for f in findings
            if f.sink.startswith("model_weights::") and f.present
        ],
        "processor_attestations_required": [f.sink for f in findings if f.attestation_required and f.present],
    }


def main(argv: list[str]) -> int:
    if len(argv) != 2:
        print("usage: python audit.py <subject_id>", file=sys.stderr)
        return 2
    subject_id = argv[1]
    findings = audit(subject_id)
    report = attestation_stub(subject_id, findings)
    print(json.dumps(report, indent=2))
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Step 3 — Run it against a subject present in multiple sinks

```bash
python3 audit.py u-001
```

**Expected output** (keys and order deterministic; whitespace from `json.dumps`):

```json
{
  "subject_id": "u-001",
  "intake_source": "DSR portal / email / API",
  "clock": "GDPR Art. 12(3) — one month, extendable by two further months with reason",
  "sinks": [
    {
      "sink": "app_db",
      "present": true,
      "details": "user row: {'subject_id': 'u-001', 'name': 'A. Example', 'email': 'a@example.com'}",
      "erasure_action": "DELETE WHERE subject_id = ?",
      "cost_class": "cheap",
      "attestation_required": false
    },
    {
      "sink": "object_store",
      "present": true,
      "details": "keys: ['attachments/u-001/scan.pdf']",
      "erasure_action": "DELETE object_store keys",
      "cost_class": "cheap",
      "attestation_required": false
    },
    {
      "sink": "prompt_logs",
      "present": true,
      "details": "1 row(s)",
      "erasure_action": "redact or expire log rows + confirm retention job",
      "cost_class": "medium",
      "attestation_required": false
    },
    {
      "sink": "retrieval_index",
      "present": true,
      "details": "doc_ids: ['d-010']",
      "erasure_action": "drop docs + re-index embeddings; confirm prior-version eviction",
      "cost_class": "medium",
      "attestation_required": false
    },
    {
      "sink": "backups",
      "present": true,
      "details": "snap_ids: ['s-2026-10-01', 's-2026-11-01']",
      "erasure_action": "mark for crypto-shred on next backup rotation; document retention tail",
      "cost_class": "medium",
      "attestation_required": true
    },
    {
      "sink": "model_weights::v2.3.0",
      "present": true,
      "details": "status=retired, weights=s3://models/v2.3.0/weights.safetensors, lora=['s3://models/v2.3.0/support-lora.safetensors']",
      "erasure_action": "UNRESOLVED IN THIS LAB — unlearning decision tree per mod-110: (1) is this version still in use? (2) SISA / approximate / LLM-unlearning / retrain-from-trimmed-corpus? (3) residual-MIA verification. If retired, document retention-of-weights policy; if serving, escalate.",
      "cost_class": "hard",
      "attestation_required": false
    },
    {
      "sink": "model_weights::v2.4.0",
      "present": true,
      "details": "status=serving, weights=s3://models/v2.4.0/weights.safetensors, lora=['s3://models/v2.4.0/support-lora.safetensors']",
      "erasure_action": "UNRESOLVED IN THIS LAB — unlearning decision tree per mod-110: (1) is this version still in use? (2) SISA / approximate / LLM-unlearning / retrain-from-trimmed-corpus? (3) residual-MIA verification. If retired, document retention-of-weights policy; if serving, escalate.",
      "cost_class": "very-hard",
      "attestation_required": false
    }
  ],
  "unresolved_requires_unlearning_decision": [
    "model_weights::v2.3.0",
    "model_weights::v2.4.0"
  ],
  "processor_attestations_required": [
    "backups"
  ]
}
```

Now try a subject whose data trained the *retired* model but not the *serving* model:

```bash
python3 audit.py u-002
```

Confirm by eye: `model_weights::v2.3.0.present == true` with `cost_class == "hard"` (retired), `model_weights::v2.4.0.present == false`, and `unresolved_requires_unlearning_decision` contains only `model_weights::v2.3.0`. This is the exact shape chapter 02 describes — the app DB row is cheap, the retired model's weights are *hard* (document the retention-of-weights policy; the unlearning decision narrows), and the serving model is not an unresolved item *for this subject* because it was never trained on their data.

## Step 4 — Add the pytest suite

`test_audit.py`:

```python
"""Tests for the DSR cross-sink audit tool."""
import pytest

from audit import audit, attestation_stub


def _by_sink(findings):
    return {f.sink: f for f in findings}


def test_u001_hits_every_sink_and_both_model_versions():
    findings = _by_sink(audit("u-001"))
    for sink in ("app_db", "object_store", "prompt_logs", "retrieval_index", "backups"):
        assert findings[sink].present, sink
    assert findings["model_weights::v2.3.0"].present
    assert findings["model_weights::v2.4.0"].present


def test_cost_classes_match_chapter_02_ordering():
    findings = _by_sink(audit("u-001"))
    assert findings["app_db"].cost_class == "cheap"
    assert findings["object_store"].cost_class == "cheap"
    assert findings["prompt_logs"].cost_class == "medium"
    assert findings["retrieval_index"].cost_class == "medium"
    assert findings["backups"].cost_class == "medium"
    # retired weights = hard; serving weights = very-hard.
    assert findings["model_weights::v2.3.0"].cost_class == "hard"
    assert findings["model_weights::v2.4.0"].cost_class == "very-hard"


def test_u002_still_touches_retired_weights_even_without_serving_weights():
    findings = _by_sink(audit("u-002"))
    assert findings["model_weights::v2.3.0"].present
    assert not findings["model_weights::v2.4.0"].present


def test_attestation_stub_lists_unresolved_weights_and_processor_backups():
    findings = audit("u-001")
    report = attestation_stub("u-001", findings)
    assert report["clock"].startswith("GDPR Art. 12(3)")
    assert set(report["unresolved_requires_unlearning_decision"]) == {
        "model_weights::v2.3.0", "model_weights::v2.4.0",
    }
    assert report["processor_attestations_required"] == ["backups"]


def test_absent_subject_surfaces_no_false_positives():
    findings = _by_sink(audit("u-does-not-exist"))
    for f in findings.values():
        assert not f.present, f.sink


@pytest.mark.parametrize("subject_id", ["u-001", "u-002", "u-003"])
def test_every_subject_produces_seven_sink_rows(subject_id):
    # 5 ordinary sinks + 2 model-weight versions.
    findings = audit(subject_id)
    assert len(findings) == 7
```

Run:

```bash
pytest -q test_audit.py
```

**Expected:**

```
........                                                                 [100%]
8 passed in 0.0Xs
```

## Step 5 — Wire the audit output into the Art. 72 privacy-monitoring interface

Chapter 03 names the privacy-slice signal set the post-market monitoring plan reports — including **DSR volume + resolution time per sink**. Write a small aggregation on top of the audit that returns the signal shape that plan would consume. Add this to the bottom of `audit.py`:

```python
def dsr_signal_summary(subject_ids: list[str]) -> dict:
    """Minimum Art. 72 privacy-slice signal: DSR volume and per-sink presence counts.

    In production you would also carry resolution-time (clock-start → clock-stop
    per sink). For this lab we expose the volume + presence slice only.
    """
    per_sink_hits: dict[str, int] = {}
    unresolved_count = 0
    for sid in subject_ids:
        for f in audit(sid):
            per_sink_hits[f.sink] = per_sink_hits.get(f.sink, 0) + (1 if f.present else 0)
            if f.sink.startswith("model_weights::") and f.present:
                unresolved_count += 1
    return {
        "dsr_requests": len(subject_ids),
        "per_sink_present_count": per_sink_hits,
        "unresolved_weights_decisions": unresolved_count,
    }
```

And a quick test (append to `test_audit.py`):

```python
def test_art_72_signal_shape():
    from audit import dsr_signal_summary
    summary = dsr_signal_summary(["u-001", "u-002", "u-003"])
    assert summary["dsr_requests"] == 3
    # u-001 and u-002 and u-003 each appear in backups.
    assert summary["per_sink_present_count"]["backups"] == 3
    # Four weights-level unresolved items: u-001 x 2 versions, u-002 x retired, u-003 x serving.
    assert summary["unresolved_weights_decisions"] == 4
```

Re-run:

```bash
pytest -q test_audit.py
```

**Expected:**

```
.........                                                                [100%]
9 passed in 0.0Xs
```

## Step 6 — Pick one deferral and write it down

Chapter 02 is explicit: the weights-level unlearning decision is `mod-110-machine-unlearning-and-dsr` territory, not something this role closes in a DPIA alone. Pick **one** of the unresolved items from the Step 3 output and write 3–5 sentences — a comment at the top of `audit.py` is fine — that answer:

- Which model version and subject you'd escalate.
- Which handoff on chapter 08's ladder owns the decision (consult `mod-110` and chapter 08's "handoff 2" + "handoff 3" scenarios — the architect at L50 does **not** own this; the engineer at L30 does, with evidence routed up to the L35 release-assurance peer and the DPO).
- What evidence you'd present the DPO so they can sign the data-subject reply under the Art. 12(3) clock.

Keep the paragraph. It is the shape your DSR runbook section in `mod-110` and `mod-111` reuses.

## Checkpoint

You pass this lab when **all four** of the following are true:

- [ ] `python3 audit.py u-001` matches the Step 3 JSON (or diverges only in details you can defend).
- [ ] `pytest -q test_audit.py` is green across all nine tests.
- [ ] You can state, without rereading chapter 02, why the backups sink alone carries `attestation_required: true` (processor attestation chain) and why the model-weights sinks do not (the unlearning *decision record* is the internal evidence unit, not a processor attestation).
- [ ] Your Step 6 paragraph names the L30 / L35 / DPO handoff for a weights-level unlearning escalation — not "escalate to the architect" and not "escalate to legal", both of which chapter 08 explicitly rules out for this decision.
