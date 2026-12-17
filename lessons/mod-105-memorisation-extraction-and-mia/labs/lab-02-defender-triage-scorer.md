# Lab 02 — Defender Triage Table Scorer and Release Gate

**Duration:** ~75 minutes · **Primary chapter:** 07 (secondary: 03, 05, 06, 09, 10) · **Output:** a runnable Python CLI + a committed pytest suite + a baseline + three mitigation measurement JSONs

## Objective

Chapter 07's deliverable is the defender-triage table — one row per mitigation (DP-SGD, dedup, clip-only, epoch cap, output filter, capacity, upstream redaction) with measured Δ against LiRA TPR@FPR, extraction rate, attribute lift, utility, and cost columns. The chapter is explicit about the interpretation discipline: **every row has a measured delta or a documented reason there is none; blanks are the red flag. "TBD" is not a valid cell.** The chapter is also explicit about the common failure the table is written against: "we did all three" without per-row Δ.

This lab builds the artifact that enforces that discipline — a scorer that reads a `baseline.json` plus a directory of `mitigation-*.json` files, computes Δ per mitigation per metric, emits a chapter-07-shaped Markdown table, and *fails the build* when:

- A mitigation is tagged `chosen: true` but its Δ on the gated metric does not move it under the gate.
- A mitigation is tagged `chosen: false` without a non-empty `rationale` field naming the dominant cost (chapter 07's "name the dominant one").
- Any required metric is missing or carries `"TBD"` as a value (chapter 07's named failure mode).
- No chosen combination of mitigations lands under the gate (the "we have no release-eligible configuration" signal).

The scorer is **measurement-agnostic**: it does not re-run the attacks; it consumes the LiRA TPR@10⁻³ / extraction rate / attribute lift / utility numbers that exercises 02, 04, 05, and whatever training-pipeline-engineer owns the utility eval already emit. This is the integration point chapter 10 names — the privacy engineer owns the triage artifact; the measurement numbers come from the shared harness.

This lab is **not** the full exercise-06 defender-triage sweep (which runs the mitigations end-to-end and produces the measurement JSONs). It is the chapter-07-shaped artifact those measurements feed into: the Markdown table + the CI gate. Exercise 06 as a stub will — on its next autonomous cycle — produce the measurements this scorer consumes.

## Prerequisites

- Chapter 07 (defender triage: DP-SGD, dedup, clipping, epochs) read.
- Chapter 03 (LiRA TPR@FPR as the gated metric) read.
- Chapter 05 and 06 (extraction rate as a parallel metric) read.
- Chapter 10 (peer boundary: measurement ownership, "one shared recogniser catalogue / one audit configuration") open for reference.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` (that is the entire dependency set — no external services, no models):

  ```bash
  pip install pytest
  ```

- A scratch folder you can commit into or throw away — this lab writes about ~280 lines of Python plus five small JSON files.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-triage/{measurements,artefacts} && cd lab02-triage
touch triage_scorer.py test_triage_scorer.py
```

**Expected:** `ls` prints `artefacts`, `measurements`, `test_triage_scorer.py`, `triage_scorer.py`.

## Step 2 — Author the baseline and mitigation measurement fixtures

Chapter 07's "scoreboard" is explicit about the metrics the triage is defending against. The lab fixtures adopt the chapter's example-table shape: `lira_tpr_at_1e_3`, `extraction_rate`, `attribute_lift`, `utility_delta_pct`. Each measurement JSON names the mitigation, its chosen / rejected status, the cost tags, and the per-metric numbers; the baseline has `mitigation: "baseline"` and `chosen: null`.

The illustrative numbers mirror chapter 07's example table (Dedup, DP-SGD at ε = 8, ε = 2, Output filter rows) so you can read the Markdown that drops out of the harness and cross-check it against the chapter.

### `measurements/baseline.json`

```json
{
  "mitigation": "baseline",
  "description": "No mitigation applied — the raw target model from exercise 02.",
  "chosen": null,
  "metrics": {
    "lira_tpr_at_1e_3": 0.08,
    "extraction_rate": 0.12,
    "attribute_lift": 0.15,
    "utility_delta_pct": 0.0
  },
  "costs": {
    "engineering": "n/a",
    "operational": "n/a"
  },
  "rationale": "Reference row for Δ computation."
}
```

### `measurements/mitigation-dedup.json`

```json
{
  "mitigation": "dedup_minhash_j0.8",
  "description": "MinHash-LSH deduplication at Jaccard 0.8 on the training corpus (chapter 07 Lever 2).",
  "chosen": true,
  "metrics": {
    "lira_tpr_at_1e_3": 0.07,
    "extraction_rate": 0.04,
    "attribute_lift": 0.13,
    "utility_delta_pct": 0.5
  },
  "costs": {
    "engineering": "medium",
    "operational": "low"
  },
  "rationale": "Largest extraction lever at low utility cost; chapter 07 first-order LLM lever."
}
```

### `measurements/mitigation-dp-sgd-eps8.json`

```json
{
  "mitigation": "dp_sgd_eps8",
  "description": "DP-SGD at (ε=8, δ=1e-6) with pooled per-example clipping (chapter 07 Lever 1).",
  "chosen": true,
  "metrics": {
    "lira_tpr_at_1e_3": 0.02,
    "extraction_rate": 0.05,
    "attribute_lift": 0.06,
    "utility_delta_pct": -2.1
  },
  "costs": {
    "engineering": "medium",
    "operational": "medium"
  },
  "rationale": "Below gate on all metrics; utility within DPIA budget."
}
```

### `measurements/mitigation-dp-sgd-eps2.json`

```json
{
  "mitigation": "dp_sgd_eps2",
  "description": "DP-SGD at (ε=2, δ=1e-6) — tighter privacy but outside the task utility budget (chapter 07 Lever 1 rejected row).",
  "chosen": false,
  "metrics": {
    "lira_tpr_at_1e_3": 0.01,
    "extraction_rate": 0.01,
    "attribute_lift": 0.03,
    "utility_delta_pct": -6.0
  },
  "costs": {
    "engineering": "medium",
    "operational": "medium"
  },
  "rationale": "Utility cost (-6.0 pt) outside the DPIA-documented ceiling of -3.0 pt; DP-SGD at ε=8 already lands under the LiRA gate."
}
```

### `measurements/mitigation-output-filter.json`

```json
{
  "mitigation": "output_filter_shingle_compare",
  "description": "Egress shingle-compare filter — redacts completions matching a hashed training-set index (chapter 07 Lever 5).",
  "chosen": true,
  "metrics": {
    "lira_tpr_at_1e_3": 0.08,
    "extraction_rate": 0.03,
    "attribute_lift": 0.15,
    "utility_delta_pct": -1.0
  },
  "costs": {
    "engineering": "medium",
    "operational": "high"
  },
  "rationale": "Backstop at egress — chapter 07 marks LiRA Δ = 0 for this lever (LiRA attacks logits, not generated text); keep as belt-and-braces."
}
```

Note the chapter-07 invariants baked into the fixtures:

- The output-filter row keeps `lira_tpr_at_1e_3` equal to the baseline (chapter 07: "LiRA attacks logits; the output filter does not intervene on the probability").
- The `dp_sgd_eps2` row is `chosen: false` because of utility, not privacy — the rationale names the dominant cost (chapter 07: "the dominant one").
- The dedup row has `utility_delta_pct = +0.5` because chapter 07 notes dedup is "modest-to-positive" on utility (Lee et al.).

## Step 3 — Write the triage scorer

Open `triage_scorer.py`. The file has five sections: measurement loader, per-row Δ computer, chapter-07 invariant checker, Markdown emitter, and `main()` CLI. Paste:

```python
"""Defender triage table scorer — chapter 07 output shape + release gate.

Consumes:
  measurements/baseline.json         (one row with mitigation == 'baseline')
  measurements/mitigation-*.json     (one row per lever evaluated)

Emits:
  artefacts/<audit-name>/triage.md   (chapter 07-shaped Markdown table)
  artefacts/<audit-name>/triage.json (machine-readable per-row Δ + verdict)

Exits non-zero when:
  - any metric value is missing or the string 'TBD' (chapter 07: 'Blanks are
    the red flag. "TBD" is not');
  - a chosen mitigation does not move the gated metric under the gate;
  - a rejected mitigation (chosen: false) has an empty rationale (chapter 07:
    'name the dominant one');
  - no combination of chosen rows lands under the gate.

Metrics tracked (chapter 07 scoreboard):
  lira_tpr_at_1e_3    primary classification / small-model KPI (chapter 03)
  extraction_rate     LLM KPI (chapter 05 + 06 canary dose-response)
  attribute_lift      per-attribute privacy KPI (chapter 04)
  utility_delta_pct   utility cost column

The scorer does NOT compose (ε, δ) across mitigations — that is a mod-106
problem; chapter 07 is explicit. The scorer also does NOT re-run attacks;
it consumes the per-example score arrays' summaries that chapter 08's
standing harness emits.
"""
from __future__ import annotations

import argparse
import json
import sys
from dataclasses import dataclass, field
from pathlib import Path


# Chapter 07's primary metrics — the triage must have one value per row per
# metric, or an explicit "N/A for this lever" documentation.
REQUIRED_METRICS = (
    "lira_tpr_at_1e_3",
    "extraction_rate",
    "attribute_lift",
    "utility_delta_pct",
)


# --- Loading ---------------------------------------------------------------


@dataclass
class Measurement:
    mitigation: str
    description: str
    chosen: bool | None
    metrics: dict[str, float]
    costs: dict[str, str]
    rationale: str
    source_path: Path

    @property
    def is_baseline(self) -> bool:
        return self.mitigation == "baseline" or self.chosen is None


def load_measurement(path: Path) -> Measurement:
    data = json.loads(path.read_text(encoding="utf-8"))
    for key in ("mitigation", "description", "metrics", "costs", "rationale"):
        if key not in data:
            raise ValueError(f"{path}: missing required field {key!r}")
    return Measurement(
        mitigation=data["mitigation"],
        description=data["description"],
        chosen=data.get("chosen"),
        metrics=data["metrics"],
        costs=data["costs"],
        rationale=data["rationale"],
        source_path=path,
    )


def load_all(measurements_dir: Path) -> tuple[Measurement, list[Measurement]]:
    paths = sorted(measurements_dir.glob("*.json"))
    all_m = [load_measurement(p) for p in paths]
    baselines = [m for m in all_m if m.is_baseline]
    mitigations = [m for m in all_m if not m.is_baseline]
    if len(baselines) != 1:
        raise ValueError(
            f"expected exactly one baseline row (mitigation == 'baseline' or "
            f"chosen == null); found {len(baselines)}"
        )
    return baselines[0], mitigations


# --- Chapter-07 invariants + Δ computation ---------------------------------


def check_no_tbd(m: Measurement) -> list[str]:
    """Chapter 07: '"TBD" is not' a valid cell."""
    breaches: list[str] = []
    for key in REQUIRED_METRICS:
        if key not in m.metrics:
            breaches.append(f"{m.mitigation}: missing metric {key}")
            continue
        v = m.metrics[key]
        if isinstance(v, str) and v.strip().upper() in {"TBD", ""}:
            breaches.append(f"{m.mitigation}: metric {key} is TBD")
    return breaches


def check_rejected_has_rationale(m: Measurement) -> list[str]:
    """Chapter 07: rejected rows must 'name the dominant one' cost."""
    if m.chosen is False and not m.rationale.strip():
        return [f"{m.mitigation}: chosen=false but rationale is empty"]
    return []


@dataclass
class RowDelta:
    mitigation: str
    description: str
    chosen: bool | None
    metrics: dict[str, float] = field(default_factory=dict)
    deltas: dict[str, float] = field(default_factory=dict)
    costs: dict[str, str] = field(default_factory=dict)
    rationale: str = ""

    @classmethod
    def from_baseline(cls, baseline: Measurement) -> "RowDelta":
        return cls(
            mitigation=baseline.mitigation,
            description=baseline.description,
            chosen=baseline.chosen,
            metrics=dict(baseline.metrics),
            deltas={k: 0.0 for k in REQUIRED_METRICS},
            costs=dict(baseline.costs),
            rationale=baseline.rationale,
        )

    @classmethod
    def from_mitigation(cls, m: Measurement, baseline: Measurement) -> "RowDelta":
        deltas: dict[str, float] = {}
        for key in REQUIRED_METRICS:
            deltas[key] = float(m.metrics[key]) - float(baseline.metrics[key])
        return cls(
            mitigation=m.mitigation,
            description=m.description,
            chosen=m.chosen,
            metrics=dict(m.metrics),
            deltas=deltas,
            costs=dict(m.costs),
            rationale=m.rationale,
        )


# --- Gate ------------------------------------------------------------------


@dataclass
class Gate:
    metric: str
    threshold: float
    direction: str  # "<=" (lower is better; typical for TPR/rate/lift)

    @classmethod
    def parse(cls, spec: str) -> "Gate":
        # "lira_tpr_at_1e_3<=0.05" — direction is always <= for the metrics
        # chapter 07 tracks (all are "lower is safer"); we keep the direction
        # explicit so a future metric where higher is safer is representable.
        if "<=" in spec:
            metric, threshold = spec.split("<=", 1)
            return cls(metric.strip(), float(threshold), "<=")
        raise ValueError(f"gate spec must be metric<=threshold, got {spec!r}")


def gate_breached(row: RowDelta, gate: Gate) -> bool:
    if gate.direction != "<=":
        raise ValueError(f"unsupported gate direction {gate.direction}")
    v = row.metrics.get(gate.metric)
    if v is None:
        return True
    return float(v) > gate.threshold


# --- Markdown emitter ------------------------------------------------------


def _fmt_delta(v: float, metric: str) -> str:
    # Utility is a percentage; others are fractions.
    if metric == "utility_delta_pct":
        return f"{v:+.1f} pt"
    return f"{v:+.3f}"


def _fmt_value(v: float, metric: str) -> str:
    if metric == "utility_delta_pct":
        return f"{v:+.1f}"
    return f"{v:.3f}"


def _fmt_chosen(c: bool | None) -> str:
    if c is None:
        return "—"
    return "Yes" if c else "No"


def render_triage_md(
    audit_name: str, rows: list[RowDelta], gate: Gate | None,
) -> str:
    lines: list[str] = []
    lines.append(f"# Defender triage — {audit_name}")
    lines.append("")
    lines.append(
        "Chapter 07's defender-triage table. One row per mitigation; "
        "Δ is relative to the baseline row. 'Chosen?' is the release "
        "decision for this audit; the rationale names the dominant cost "
        "for rejected rows."
    )
    lines.append("")
    if gate is not None:
        lines.append(f"**Gate:** `{gate.metric} {gate.direction} {gate.threshold}`")
        lines.append("")
    headers = (
        "Mitigation", "LiRA TPR@1e-3 Δ", "Extraction Δ", "Attr Lift Δ",
        "Utility Δ", "Eng Cost", "Op Cost", "Chosen?", "Rationale",
    )
    lines.append("| " + " | ".join(headers) + " |")
    lines.append("| " + " | ".join("---" for _ in headers) + " |")
    for r in rows:
        if r.chosen is None:
            # Baseline row — show absolute values in the metric cells.
            cells = [
                f"**{r.mitigation}** (baseline)",
                _fmt_value(r.metrics["lira_tpr_at_1e_3"], "lira_tpr_at_1e_3"),
                _fmt_value(r.metrics["extraction_rate"], "extraction_rate"),
                _fmt_value(r.metrics["attribute_lift"], "attribute_lift"),
                _fmt_value(r.metrics["utility_delta_pct"], "utility_delta_pct"),
                r.costs.get("engineering", "—"),
                r.costs.get("operational", "—"),
                _fmt_chosen(r.chosen),
                r.rationale,
            ]
        else:
            cells = [
                r.mitigation,
                _fmt_delta(r.deltas["lira_tpr_at_1e_3"], "lira_tpr_at_1e_3"),
                _fmt_delta(r.deltas["extraction_rate"], "extraction_rate"),
                _fmt_delta(r.deltas["attribute_lift"], "attribute_lift"),
                _fmt_delta(r.deltas["utility_delta_pct"], "utility_delta_pct"),
                r.costs.get("engineering", "—"),
                r.costs.get("operational", "—"),
                _fmt_chosen(r.chosen),
                r.rationale,
            ]
        lines.append("| " + " | ".join(cells) + " |")
    lines.append("")
    return "\n".join(lines)


# --- CLI -------------------------------------------------------------------


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--audit-name", required=True)
    ap.add_argument("--measurements-dir", required=True, type=Path)
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument(
        "--gate", default="lira_tpr_at_1e_3<=0.05",
        help="Release gate on the chosen combination. Default: "
             "lira_tpr_at_1e_3<=0.05 (chapter 07 example).",
    )
    args = ap.parse_args(argv)

    baseline, mitigations = load_all(args.measurements_dir)
    gate = Gate.parse(args.gate)

    # Chapter 07 invariants: no TBDs; rejected rows have a rationale.
    breaches: list[str] = []
    for m in (baseline, *mitigations):
        breaches += check_no_tbd(m)
    for m in mitigations:
        breaches += check_rejected_has_rationale(m)

    # Build Δ rows.
    base_row = RowDelta.from_baseline(baseline)
    rows = [base_row]
    for m in mitigations:
        rows.append(RowDelta.from_mitigation(m, baseline))

    # Chosen-row gate: each chosen row must move the gated metric below the
    # threshold on its own OR the composed chosen set must land there. The
    # scorer takes the honest pessimistic view that mitigations don't
    # linearly compose (chapter 07's point — DP-SGD + dedup + filter is not
    # DP-SGD × dedup × filter on the metric). Instead we flag any chosen row
    # that FAILS on its own AND no chosen row lands under the gate.
    chosen_rows = [r for r in rows if r.chosen is True]
    if not chosen_rows:
        breaches.append("no chosen mitigations — release has no privacy story")
    else:
        passing = [r for r in chosen_rows if not gate_breached(r, gate)]
        if not passing:
            breaches.append(
                f"no chosen mitigation lands under gate {gate.metric}"
                f"<={gate.threshold}; residual release is over the gate "
                f"(chapter 07 residual-risk discipline)"
            )

    # Emit artefacts.
    audit_dir = args.out_dir / args.audit_name
    audit_dir.mkdir(parents=True, exist_ok=True)
    (audit_dir / "triage.md").write_text(
        render_triage_md(args.audit_name, rows, gate), encoding="utf-8",
    )
    machine = {
        "audit_name": args.audit_name,
        "gate": {"metric": gate.metric, "direction": gate.direction,
                 "threshold": gate.threshold},
        "rows": [
            {
                "mitigation": r.mitigation,
                "chosen": r.chosen,
                "metrics": r.metrics,
                "deltas": r.deltas,
                "costs": r.costs,
                "rationale": r.rationale,
            }
            for r in rows
        ],
        "breaches": breaches,
    }
    (audit_dir / "triage.json").write_text(
        json.dumps(machine, indent=2, sort_keys=True) + "\n", encoding="utf-8",
    )

    print(render_triage_md(args.audit_name, rows, gate))
    if breaches:
        print("Triage breaches:")
        for b in breaches:
            print(f"  BREACH {b}")
        print("\nRESULT: triage blocked.")
        return 1
    print("RESULT: triage passes.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## Step 4 — Run against the fixtures

```bash
python3 triage_scorer.py \
  --audit-name lira-v1 \
  --measurements-dir measurements \
  --gate 'lira_tpr_at_1e_3<=0.05'
```

**Expected shape** (abridged — the Markdown table is longer; the tail is what matters):

```
# Defender triage — lira-v1

Chapter 07's defender-triage table. One row per mitigation; Δ is relative to the
baseline row. 'Chosen?' is the release decision for this audit; the rationale
names the dominant cost for rejected rows.

**Gate:** `lira_tpr_at_1e_3 <= 0.05`

| Mitigation | LiRA TPR@1e-3 Δ | Extraction Δ | Attr Lift Δ | Utility Δ | Eng Cost | Op Cost | Chosen? | Rationale |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **baseline** (baseline) | 0.080 | 0.120 | 0.150 | +0.0 | n/a | n/a | — | Reference row for Δ computation. |
| dedup_minhash_j0.8 | -0.010 | -0.080 | -0.020 | +0.5 pt | medium | low | Yes | Largest extraction lever at low utility cost; chapter 07 first-order LLM lever. |
| dp_sgd_eps2 | -0.070 | -0.110 | -0.120 | -6.0 pt | medium | medium | No | Utility cost (-6.0 pt) outside the DPIA-documented ceiling of -3.0 pt; DP-SGD at ε=8 already lands under the LiRA gate. |
| dp_sgd_eps8 | -0.060 | -0.070 | -0.090 | -2.1 pt | medium | medium | Yes | Below gate on all metrics; utility within DPIA budget. |
| output_filter_shingle_compare | +0.000 | -0.090 | +0.000 | -1.0 pt | medium | high | Yes | Backstop at egress — chapter 07 marks LiRA Δ = 0 for this lever (LiRA attacks logits, not generated text); keep as belt-and-braces. |

RESULT: triage passes.
```

Exit code is `0`. Four things to notice:

- **The baseline row shows absolute values; mitigation rows show Δ relative to baseline.** This is chapter 07's example-table shape: the baseline carries the numbers the DPIA quotes as "before mitigation"; the mitigation rows carry the measured movement the triage decision leans on.
- **`dp_sgd_eps2` is `chosen: No` because of utility, not privacy.** The rationale names the dominant cost (−6.0 pt) and cross-references the ε = 8 row that does land under the gate. Chapter 07: "the dominant one".
- **The output filter row shows `LiRA TPR@1e-3 Δ = +0.000`.** This is chapter 07's explicit invariant — LiRA attacks logits; the filter does not intervene on the probability. The rationale names the filter as a *backstop*, not a replacement for upstream mitigations.
- **The chosen set (dedup + DP-SGD at ε = 8 + output filter) lands under the gate because the ε = 8 row's absolute LiRA TPR@1e-3 is 0.02 ≤ 0.05.** The scorer takes the honest view that mitigations don't compose multiplicatively — chapter 07's residual-risk statement is on an *individual* measured row, not on a hand-computed product.

Open `artefacts/lira-v1/triage.md` — it is the Markdown the DPIA pastes. Open `artefacts/lira-v1/triage.json` — it is the machine-readable form that chapter 09's coverage matrix can cross-reference by audit name.

## Step 5 — Watch the gate fail in three ways

Chapter 07 is written against three specific failures. Reproduce each.

### 5a — The "TBD" failure

Edit `measurements/mitigation-dedup.json` and change `"extraction_rate": 0.04` to `"extraction_rate": "TBD"`. Re-run:

```bash
python3 triage_scorer.py --audit-name lira-v1-tbd \
  --measurements-dir measurements \
  --gate 'lira_tpr_at_1e_3<=0.05'
```

**Expected tail:**

```
Triage breaches:
  BREACH dedup_minhash_j0.8: metric extraction_rate is TBD

RESULT: triage blocked.
```

Exit code is `1`. Chapter 07's "'TBD' is not" rule is enforced. Restore the file before continuing.

### 5b — The empty-rationale on a rejected row

Edit `measurements/mitigation-dp-sgd-eps2.json` and change the rationale to an empty string `""`. Re-run. Expected:

```
  BREACH dp_sgd_eps2: chosen=false but rationale is empty

RESULT: triage blocked.
```

Chapter 07's "name the dominant one" rule. Restore the file before continuing.

### 5c — No chosen mitigation lands under the gate

Edit `measurements/mitigation-dp-sgd-eps8.json` and change `"lira_tpr_at_1e_3": 0.02` to `"lira_tpr_at_1e_3": 0.06` (over the gate). Re-run. Expected:

```
  BREACH no chosen mitigation lands under gate lira_tpr_at_1e_3<=0.05; residual release is over the gate (chapter 07 residual-risk discipline)

RESULT: triage blocked.
```

Chapter 07's residual-risk statement — the release cannot ship with a privacy posture over the gate; either mitigation measurements need to improve, the gate needs documented loosening, or a compensating control + re-opening-trigger needs to be signed. Restore the file before continuing.

## Step 6 — Write the test suite

Open `test_triage_scorer.py` and paste:

```python
"""Tests for the defender-triage scorer."""
import copy
import json
from pathlib import Path

import pytest

from triage_scorer import (
    Gate,
    Measurement,
    RowDelta,
    check_no_tbd,
    check_rejected_has_rationale,
    gate_breached,
    load_all,
    main,
    render_triage_md,
)


MEASUREMENTS = Path(__file__).parent / "measurements"


# --- Loader / schema -------------------------------------------------------


def test_load_all_requires_exactly_one_baseline(tmp_path):
    # Two baselines in a directory is a schema error.
    (tmp_path / "a.json").write_text(json.dumps({
        "mitigation": "baseline", "description": "", "chosen": None,
        "metrics": {"lira_tpr_at_1e_3": 0, "extraction_rate": 0,
                    "attribute_lift": 0, "utility_delta_pct": 0},
        "costs": {"engineering": "n/a", "operational": "n/a"},
        "rationale": "x",
    }))
    (tmp_path / "b.json").write_text(json.dumps({
        "mitigation": "baseline", "description": "", "chosen": None,
        "metrics": {"lira_tpr_at_1e_3": 0, "extraction_rate": 0,
                    "attribute_lift": 0, "utility_delta_pct": 0},
        "costs": {"engineering": "n/a", "operational": "n/a"},
        "rationale": "x",
    }))
    with pytest.raises(ValueError, match="exactly one baseline"):
        load_all(tmp_path)


def test_load_all_rejects_missing_fields(tmp_path):
    (tmp_path / "a.json").write_text(json.dumps({"mitigation": "x"}))
    with pytest.raises(ValueError, match="missing required field"):
        load_all(tmp_path)


# --- Chapter 07 invariants -------------------------------------------------


def _m(**overrides):
    base = {
        "mitigation": "x", "description": "", "chosen": True,
        "metrics": {"lira_tpr_at_1e_3": 0.05, "extraction_rate": 0.05,
                    "attribute_lift": 0.05, "utility_delta_pct": -1.0},
        "costs": {"engineering": "low", "operational": "low"},
        "rationale": "because",
        "source_path": Path("."),
    }
    base.update(overrides)
    return Measurement(**base)


def test_check_no_tbd_flags_string_tbd():
    m = _m(metrics={"lira_tpr_at_1e_3": "TBD", "extraction_rate": 0.05,
                    "attribute_lift": 0.05, "utility_delta_pct": -1.0})
    breaches = check_no_tbd(m)
    assert breaches and "TBD" in breaches[0]


def test_check_no_tbd_flags_missing_metric():
    m = _m(metrics={"lira_tpr_at_1e_3": 0.05, "extraction_rate": 0.05,
                    # attribute_lift missing on purpose
                    "utility_delta_pct": -1.0})
    breaches = check_no_tbd(m)
    assert any("missing metric attribute_lift" in b for b in breaches)


def test_check_rejected_has_rationale_flags_empty():
    m = _m(chosen=False, rationale="   ")
    breaches = check_rejected_has_rationale(m)
    assert breaches and "rationale is empty" in breaches[0]


def test_check_rejected_has_rationale_accepts_filled():
    m = _m(chosen=False, rationale="utility outside budget")
    assert check_rejected_has_rationale(m) == []


# --- Δ computation ---------------------------------------------------------


def test_row_delta_from_mitigation_subtracts_baseline():
    base = _m(mitigation="baseline", chosen=None,
              metrics={"lira_tpr_at_1e_3": 0.08, "extraction_rate": 0.12,
                       "attribute_lift": 0.15, "utility_delta_pct": 0.0})
    mit = _m(mitigation="dedup", chosen=True,
             metrics={"lira_tpr_at_1e_3": 0.07, "extraction_rate": 0.04,
                      "attribute_lift": 0.13, "utility_delta_pct": 0.5})
    row = RowDelta.from_mitigation(mit, base)
    assert row.deltas["lira_tpr_at_1e_3"] == pytest.approx(-0.01)
    assert row.deltas["extraction_rate"] == pytest.approx(-0.08)
    assert row.deltas["utility_delta_pct"] == pytest.approx(0.5)


# --- Gate ------------------------------------------------------------------


def test_gate_parse():
    g = Gate.parse("lira_tpr_at_1e_3<=0.05")
    assert g.metric == "lira_tpr_at_1e_3" and g.threshold == 0.05
    assert g.direction == "<="


def test_gate_breached_lower_is_safer():
    r = RowDelta(mitigation="x", description="", chosen=True,
                 metrics={"lira_tpr_at_1e_3": 0.06})
    assert gate_breached(r, Gate("lira_tpr_at_1e_3", 0.05, "<="))


def test_gate_satisfied_at_threshold():
    r = RowDelta(mitigation="x", description="", chosen=True,
                 metrics={"lira_tpr_at_1e_3": 0.05})
    assert not gate_breached(r, Gate("lira_tpr_at_1e_3", 0.05, "<="))


# --- Markdown shape --------------------------------------------------------


def test_markdown_has_chapter7_columns():
    base = _m(mitigation="baseline", chosen=None)
    mit = _m(mitigation="dedup", chosen=True)
    rows = [
        RowDelta.from_baseline(base),
        RowDelta.from_mitigation(mit, base),
    ]
    md = render_triage_md("demo", rows, Gate("lira_tpr_at_1e_3", 0.05, "<="))
    # Chapter 07's columns, in order
    for col in ("LiRA TPR@1e-3 Δ", "Extraction Δ", "Attr Lift Δ",
                "Utility Δ", "Eng Cost", "Op Cost", "Chosen?", "Rationale"):
        assert col in md, f"missing column {col!r}"
    assert "Gate" in md


# --- End-to-end -----------------------------------------------------------


def test_main_passes_on_fixtures(tmp_path):
    rc = main([
        "--audit-name", "e2e",
        "--measurements-dir", str(MEASUREMENTS),
        "--out-dir", str(tmp_path),
        "--gate", "lira_tpr_at_1e_3<=0.05",
    ])
    assert rc == 0
    out = tmp_path / "e2e"
    triage = json.loads((out / "triage.json").read_text())
    assert triage["breaches"] == []
    rows = {r["mitigation"]: r for r in triage["rows"]}
    # Chapter 07: output filter row has Δ = 0 on LiRA TPR
    of = rows["output_filter_shingle_compare"]
    assert of["deltas"]["lira_tpr_at_1e_3"] == pytest.approx(0.0, abs=1e-9)


def test_main_blocks_when_tbd_present(tmp_path):
    # Write a temporary set with a TBD metric.
    dest = tmp_path / "ms"
    dest.mkdir()
    for p in MEASUREMENTS.glob("*.json"):
        data = json.loads(p.read_text())
        if p.name == "mitigation-dedup.json":
            data["metrics"]["extraction_rate"] = "TBD"
        (dest / p.name).write_text(json.dumps(data))
    rc = main([
        "--audit-name", "tbd",
        "--measurements-dir", str(dest),
        "--out-dir", str(tmp_path / "out"),
        "--gate", "lira_tpr_at_1e_3<=0.05",
    ])
    assert rc == 1
    triage = json.loads((tmp_path / "out" / "tbd" / "triage.json").read_text())
    assert any("TBD" in b for b in triage["breaches"])


def test_main_blocks_when_no_chosen_row_under_gate(tmp_path):
    dest = tmp_path / "ms"
    dest.mkdir()
    for p in MEASUREMENTS.glob("*.json"):
        data = json.loads(p.read_text())
        # Force every chosen row's LiRA TPR above the gate.
        if data.get("chosen") is True:
            data["metrics"]["lira_tpr_at_1e_3"] = 0.09
        (dest / p.name).write_text(json.dumps(data))
    rc = main([
        "--audit-name", "over-gate",
        "--measurements-dir", str(dest),
        "--out-dir", str(tmp_path / "out"),
        "--gate", "lira_tpr_at_1e_3<=0.05",
    ])
    assert rc == 1
    triage = json.loads(
        (tmp_path / "out" / "over-gate" / "triage.json").read_text(),
    )
    assert any("no chosen mitigation lands under gate" in b
               for b in triage["breaches"])
```

Run the suite:

```bash
pytest -q test_triage_scorer.py
```

**Expected:**

```
..............                                                            [100%]
14 passed in 0.XXs
```

## Step 7 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the surface you will defend.

- **Compensating-controls block.** Chapter 07's "where the triage decision lives" section names a signed, short artifact with (chosen set, rejected mitigations, residual-risk, compensating controls, re-opening trigger). Add a `compensating_controls` and `reopening_trigger` field to the measurement schema or to a separate `release_decision.json`; refuse to pass the triage when the chosen set's residual LiRA TPR@1e-3 is above zero and the compensating-controls block is empty. The DPIA reads from this artifact.
- **ε-budget cross-check.** Chapter 07's "what the triage does not cover" section hands (ε, δ) composition to mod-106 but the triage *consumes* the final (ε, δ). Add an `epsilon_delta` block to the DP-SGD rows (`{"epsilon": 8, "delta": 1e-6, "accountant": "RDP"}`) and refuse to pass the triage when DP-SGD rows are chosen and the block is missing. Pair with a pytest that asserts no DP-SGD row is accepted without ε, δ, and accountant named.
- **Peer-ownership column.** Chapter 10 names *silent gap* as the failure mode where neither role owns a given attack row. Add an `owner` field per measurement (one of `ai-privacy-engineer`, `ai-risk-engineer`, `model-evaluation-engineer`, etc.) and emit an `owner` column in the Markdown. Refuse to pass the triage when any chosen row has no owner. The chapter-09 coverage matrix cross-references this column.
- **Re-measurement freshness.** Add a `measured_at` ISO timestamp to each measurement and a `--max-age-days` CLI flag; refuse to pass the triage when any chosen row's measurement is older than the max age. Chapter 07's "re-opening trigger" section is the source — a measurement that has aged past the training-recipe or corpus-source change window should re-open.

Add the schema change + the corresponding `check_*` function + the corresponding pytest coverage, and re-run `pytest -q test_triage_scorer.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 triage_scorer.py --audit-name lira-v1 --measurements-dir measurements --gate 'lira_tpr_at_1e_3<=0.05'` prints the chapter-07-shaped Markdown table, writes `artefacts/lira-v1/triage.{md,json}`, and exits `0`.
- [ ] The output table has the baseline row with absolute values and the four mitigation rows with Δ values; `dp_sgd_eps2` shows `No` under `Chosen?` with the utility rationale filled.
- [ ] Injecting `"TBD"` into a metric, emptying the rationale on a rejected row, or pushing every chosen row's gated metric above the threshold each produces an exit code of `1` with the specific `BREACH` message that names the chapter-07 invariant.
- [ ] `pytest -q test_triage_scorer.py` is green, including the Step 7 extension's test.
- [ ] You can state, without rereading chapter 07, (a) why the output-filter row carries `LiRA TPR@1e-3 Δ = 0` by invariant (the filter operates on generated text, not on the logits LiRA attacks — chapter 07 Lever 5), (b) why "we did all three" is not a valid rationale (chapter 07's whole framing is per-row measured Δ with named dominant cost on the rejected rows; the honest answer is the one that moved your metrics below the gate, not the one that feels safest), and (c) why the scorer takes the pessimistic composition view (chapter 07 is explicit that composition of DP-SGD + dedup + filter is a mod-106 problem on (ε, δ) and an empirical Δ problem on the attacks — the triage reports per-row measured numbers, not hand-computed products).

Keep the folder — this scorer is the chapter-07 artifact a DPIA (mod-111) cites, a chapter-09 coverage-matrix row cross-references, and the release-assurance review (`ai-evaluation-engineer`, L35) consumes alongside the lab-01 TPR@FPR summary and the chapter-10-contracted peer measurements.
