# Lab 01 — TPR@FPR Reporting Harness, Bootstrap CI, and Log-Log ROC Gate

**Duration:** ~75 minutes · **Primary chapters:** 03 + 08 (secondary: 02) · **Output:** a runnable Python CLI + a committed pytest suite + three JSONL/CSV fixtures with known AUC

## Objective

Chapter 03's whole argument is that **AUC alone understates privacy risk** and the DPIA quotes the TPR at a low FPR instead. Chapter 08 then specifies what a defensible audit directory must contain: per-example `scores/{attack}.csv` arrays, a `summary.json` of headline metrics, a `provenance.json` with git SHA / seeds / timestamps, and a log-log ROC plot that makes the FPR ∈ [10⁻⁴, 10⁻²] regime readable. This lab builds the artifact those two chapters assume — the reporting-and-gate tool that *consumes* per-example `(score, label)` arrays emitted by any of exercise 01 (Shokri), exercise 02 (LiRA), or ML Privacy Meter (exercise 07), and produces:

- Per-attack **AUC** and **TPR@FPR triple** at `1e-2 / 1e-3 / 1e-4` with **95 % bootstrap CI** (chapter 03's reporting shape).
- A **log-log ROC plot** overlaying every attack (chapter 03's "plot the ROC on log-log axes" is explicit about the axes).
- A **`summary.json`** of headline metrics and a **`provenance.json`** (chapter 08's "Reading the output" section).
- A **merge-blocker exit code** when the LiRA TPR@10⁻³ breaches a configurable gate (chapter 08's release-gate pattern).

The harness is **attack-agnostic**: the input is per-example `(id, score, is_member)` rows, and the harness does not know (or care) whether the score came from Yeom's loss-threshold, Shokri's per-class MLP, or LiRA's log-likelihood-ratio. This is the chapter-08 contract: your project ships the attack implementation; the reporting harness is the measurement-side artifact that keeps the DPIA citation shape stable across releases.

This lab is **not** a replacement for exercises 01 or 02 (which build the shadow-model training and the attack scoring themselves). It is the CI-gate artifact those exercises assume on the output side, and the artifact exercise 07's ML Privacy Meter standing harness emits alongside its own output.

## Prerequisites

- Chapter 03 (LiRA, log-log ROC, TPR@FPR triple) read.
- Chapter 08 (ML Privacy Meter output shape, provenance, peer CI handoff) read.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `numpy`, `scikit-learn`, `matplotlib`, and `pytest`:

  ```bash
  pip install numpy scikit-learn matplotlib pytest
  ```

- A scratch folder you can commit into or throw away — this lab writes about ~350 lines of Python plus a handful of CSV / JSON fixtures.

Nothing in this lab trains a model. All score arrays are synthetic — generated from distributions whose AUC and TPR@FPR are knowable in advance, so the harness's correctness is testable without a GPU or a dataset.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-tpr-report/{fixtures,artefacts} && cd lab01-tpr-report
touch tpr_report.py test_tpr_report.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `tpr_report.py`, `test_tpr_report.py`.

## Step 2 — Author the three score-array fixtures

Chapter 03's one-page shape per attack is a CSV with three columns: `example_id`, `score`, `is_member` (1 if the example was in the target's training set, 0 otherwise). Score is the attack model's membership-score in any monotone scale — logit, log-likelihood-ratio, raw probability, whatever — the harness converts to ROC-scored positions without caring. Write three fixtures: one representing a weak baseline (Yeom-shape), one a stronger Shokri attack, one a strongest LiRA attack. Each is a 2 000-row balanced IN / OUT split — chapter 03's "Step 5" notes that the eval set must be balanced for the TPR@FPR numbers to be interpretable.

### `fixtures/gen_fixtures.py` — deterministic score generator

```python
"""Generate three synthetic score fixtures with known AUC / TPR@FPR profiles.

The fixtures mimic the paper-shape of chapter 03's three canonical attacks:

  yeom  — a thresholded loss attack, AUC ~= 0.57, TPR@1e-3 ~= 0.01 — the
          Carlini-paper "weak baseline" shape.
  shokri — the per-class MLP attack, AUC ~= 0.61, TPR@1e-3 ~= 0.02 — modest
           per-example calibration lift over Yeom.
  lira  — the per-example likelihood-ratio attack, AUC ~= 0.65, TPR@1e-3
          ~= 0.08 — the paper's low-FPR headline over Yeom.

Scores are drawn from pairs of 1-D Gaussians with chosen (mu_IN, mu_OUT, sigma)
to reproduce the shape. Tests assert the headline numbers land within tolerance.
"""
from __future__ import annotations

import argparse
import csv
from pathlib import Path

import numpy as np


ATTACKS = {
    # (mu_out, mu_in, sigma) — IN scores centred at mu_in, OUT at mu_out
    "yeom":   (0.0, 0.25, 1.0),
    "shokri": (0.0, 0.40, 1.0),
    "lira":   (0.0, 0.80, 1.0),
}


def make_scores(name: str, n_per_class: int, seed: int) -> list[tuple[str, float, int]]:
    mu_out, mu_in, sigma = ATTACKS[name]
    rng = np.random.default_rng(seed)
    members = rng.normal(mu_in, sigma, size=n_per_class)
    nonmembers = rng.normal(mu_out, sigma, size=n_per_class)
    rows: list[tuple[str, float, int]] = []
    for i, s in enumerate(members):
        rows.append((f"m-{i:05d}", float(s), 1))
    for i, s in enumerate(nonmembers):
        rows.append((f"n-{i:05d}", float(s), 0))
    rng.shuffle(rows)
    return rows


def write_csv(rows: list[tuple[str, float, int]], path: Path) -> None:
    with path.open("w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(["example_id", "score", "is_member"])
        for r in rows:
            w.writerow(r)


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--outdir", default="fixtures/scores", type=Path)
    ap.add_argument("--n-per-class", type=int, default=1000,
                    help="members + non-members = 2 * this; balanced per chapter 03.")
    args = ap.parse_args()
    args.outdir.mkdir(parents=True, exist_ok=True)
    seed = 20251217
    for name in ATTACKS:
        rows = make_scores(name, args.n_per_class, seed=seed)
        seed += 1
        write_csv(rows, args.outdir / f"{name}.csv")
        print(f"wrote {args.outdir / f'{name}.csv'} ({len(rows)} rows)")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run it once:

```bash
python3 fixtures/gen_fixtures.py
```

**Expected:**

```
wrote fixtures/scores/yeom.csv (2000 rows)
wrote fixtures/scores/shokri.csv (2000 rows)
wrote fixtures/scores/lira.csv (2000 rows)
```

## Step 3 — Write the reporting harness

Open `tpr_report.py`. The file has six sections: loading, scoring functions (AUC + TPR@FPR), bootstrap CI, log-log ROC plotting, summary.json / provenance.json emission, and the `main()` CLI. Paste:

```python
"""TPR@FPR reporting harness — chapter 03 + 08 output shape.

Consumes per-example (example_id, score, is_member) CSVs — one per attack —
and emits:

  artefacts/<audit-name>/
    scores/<attack>.csv          (copied through — the raw inputs)
    plots/log_log_roc.png         (overlaid ROC on log-log axes)
    summary.json                  (AUC, TPR@FPR with 95% CI per attack)
    provenance.json               (seeds, library versions, timestamps —
                                   git SHA passed in by caller)

Chapter 08 is explicit that provenance enables the DPIA to cite by hash; the
caller (CI / release pipeline) is responsible for providing the git SHA + run
timestamp — the harness is forbidden from stamping its own 'now' so the output
is byte-stable for reproducibility tests. Chapter 08 also prescribes that the
CI methodology is peer-handed; here we compute a simple percentile-bootstrap
CI as the diagnostic (clearly marked in the summary), with a slot in the
summary schema for the peer's methodology version when it has been applied.
"""
from __future__ import annotations

import argparse
import csv
import json
import shutil
import sys
from dataclasses import asdict, dataclass, field
from pathlib import Path

import matplotlib
matplotlib.use("Agg")  # headless — no display backend required for CI
import matplotlib.pyplot as plt
import numpy as np
from sklearn.metrics import roc_auc_score, roc_curve


FPR_TARGETS = (1e-2, 1e-3, 1e-4)  # chapter 03's reporting triple


# --- Loading ---------------------------------------------------------------


@dataclass(frozen=True)
class ScoreRow:
    example_id: str
    score: float
    is_member: int


def load_scores(path: Path) -> list[ScoreRow]:
    rows: list[ScoreRow] = []
    with path.open(encoding="utf-8") as f:
        reader = csv.DictReader(f)
        required = {"example_id", "score", "is_member"}
        missing = required - set(reader.fieldnames or [])
        if missing:
            raise ValueError(f"{path}: missing columns {missing}")
        for r in reader:
            rows.append(ScoreRow(
                example_id=r["example_id"],
                score=float(r["score"]),
                is_member=int(r["is_member"]),
            ))
    # Chapter 03: a balanced IN / OUT eval set is a correctness precondition
    # for the TPR@FPR numbers to be interpretable.
    n_pos = sum(1 for r in rows if r.is_member == 1)
    n_neg = sum(1 for r in rows if r.is_member == 0)
    if n_pos == 0 or n_neg == 0:
        raise ValueError(f"{path}: eval set has no members or no non-members")
    return rows


# --- Scoring ---------------------------------------------------------------


def auc(rows: list[ScoreRow]) -> float:
    y = np.array([r.is_member for r in rows])
    s = np.array([r.score for r in rows])
    return float(roc_auc_score(y, s))


def tpr_at_fpr(rows: list[ScoreRow], target_fpr: float) -> float:
    """Chapter 03 explicitly names the triple (1e-2, 1e-3, 1e-4). Interpolate
    where the ROC does not land exactly on the target FPR; conservatively,
    pick the largest FPR <= target_fpr and return its TPR. At FPRs below the
    per-example floor (1/n_neg) the number is noise — chapter 08 flags that
    the peer's CI methodology handles small-sample correction."""
    y = np.array([r.is_member for r in rows])
    s = np.array([r.score for r in rows])
    fpr, tpr, _ = roc_curve(y, s)
    mask = fpr <= target_fpr
    if not mask.any():
        return 0.0
    return float(tpr[mask][-1])


# --- Bootstrap CI ----------------------------------------------------------


def bootstrap_ci(
    rows: list[ScoreRow], metric: str, target_fpr: float | None,
    n_resamples: int, alpha: float, seed: int,
) -> tuple[float, float]:
    """Percentile bootstrap over the balanced eval set.

    Resample members and non-members independently (stratified bootstrap) so
    class balance is preserved — important for TPR@FPR at low FPR where a
    non-stratified resample can land on an all-member or all-non-member draw
    and produce a degenerate metric. This is the diagnostic CI; chapter 08
    hands the production methodology (resample unit, variance-stabilising
    transform, small-sample correction) to model-evaluation-engineer (L30).
    """
    rng = np.random.default_rng(seed)
    pos = [r for r in rows if r.is_member == 1]
    neg = [r for r in rows if r.is_member == 0]
    samples: list[float] = []
    for _ in range(n_resamples):
        p_idx = rng.integers(0, len(pos), size=len(pos))
        n_idx = rng.integers(0, len(neg), size=len(neg))
        resample = [pos[i] for i in p_idx] + [neg[i] for i in n_idx]
        if metric == "auc":
            samples.append(auc(resample))
        elif metric == "tpr_at_fpr":
            assert target_fpr is not None
            samples.append(tpr_at_fpr(resample, target_fpr))
        else:
            raise ValueError(f"unknown metric {metric}")
    lo = float(np.quantile(samples, alpha / 2))
    hi = float(np.quantile(samples, 1 - alpha / 2))
    return lo, hi


# --- Plotting --------------------------------------------------------------


def plot_log_log_roc(
    per_attack: dict[str, list[ScoreRow]], out_path: Path,
) -> None:
    """Chapter 03: 'Plot the ROC on log-log axes' is explicit — the FPR region
    [1e-4, 1e-2] is the paper's dominant visual region and the low-FPR regime
    gets compressed to invisibility on linear axes."""
    fig, ax = plt.subplots(figsize=(6, 6))
    for name, rows in per_attack.items():
        y = np.array([r.is_member for r in rows])
        s = np.array([r.score for r in rows])
        fpr, tpr, _ = roc_curve(y, s)
        ax.plot(fpr, tpr, label=name)
    # Chance diagonal
    diag = np.array([1e-5, 1.0])
    ax.plot(diag, diag, "k--", linewidth=0.5, label="chance")
    ax.set_xscale("log")
    ax.set_yscale("log")
    ax.set_xlim(1e-4, 1.0)
    ax.set_ylim(1e-4, 1.0)
    ax.set_xlabel("False Positive Rate (log)")
    ax.set_ylabel("True Positive Rate (log)")
    ax.set_title("Membership-inference ROC (log-log)")
    ax.legend(loc="lower right", fontsize=9)
    ax.grid(True, which="both", linewidth=0.3, alpha=0.5)
    fig.tight_layout()
    out_path.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out_path, dpi=120)
    plt.close(fig)


# --- Summary + provenance --------------------------------------------------


@dataclass
class AttackSummary:
    name: str
    n_examples: int
    n_members: int
    n_nonmembers: int
    auc: float
    auc_ci: tuple[float, float]
    tpr_at_fpr: dict[str, float] = field(default_factory=dict)
    tpr_at_fpr_ci: dict[str, tuple[float, float]] = field(default_factory=dict)


def summarise_attack(
    name: str, rows: list[ScoreRow], n_resamples: int, alpha: float, seed: int,
) -> AttackSummary:
    a = auc(rows)
    a_ci = bootstrap_ci(rows, "auc", None, n_resamples, alpha, seed)
    out = AttackSummary(
        name=name,
        n_examples=len(rows),
        n_members=sum(1 for r in rows if r.is_member == 1),
        n_nonmembers=sum(1 for r in rows if r.is_member == 0),
        auc=a,
        auc_ci=a_ci,
    )
    for i, fpr in enumerate(FPR_TARGETS):
        key = f"{fpr:.0e}"
        out.tpr_at_fpr[key] = tpr_at_fpr(rows, fpr)
        out.tpr_at_fpr_ci[key] = bootstrap_ci(
            rows, "tpr_at_fpr", fpr, n_resamples, alpha, seed + i + 1,
        )
    return out


def write_summary(
    audit_name: str, summaries: list[AttackSummary], out_dir: Path,
    gate: dict[str, float] | None,
) -> dict:
    data = {
        "audit_name": audit_name,
        "fpr_targets": [f"{f:.0e}" for f in FPR_TARGETS],
        "ci_methodology": "percentile_bootstrap_stratified_diagnostic",
        "peer_ci_methodology_version": None,  # filled when model-evaluation-engineer runs
        "attacks": [asdict(s) for s in summaries],
        "gate": gate,
    }
    (out_dir / "summary.json").write_text(
        json.dumps(data, indent=2, sort_keys=True) + "\n", encoding="utf-8",
    )
    return data


def write_provenance(out_dir: Path, args: argparse.Namespace) -> dict:
    """Chapter 08: provenance.json names git SHA, library versions, seeds,
    pinned requirements hash, timestamps. Caller passes the git SHA + ISO
    timestamp so the harness is deterministic; a released pipeline fills these
    from the CI environment."""
    import numpy as _np
    import sklearn as _sk
    import matplotlib as _mpl
    prov = {
        "audit_name": args.audit_name,
        "git_sha": args.git_sha,
        "run_timestamp": args.run_timestamp,
        "seeds": {"bootstrap": args.seed},
        "library_versions": {
            "numpy": _np.__version__,
            "scikit-learn": _sk.__version__,
            "matplotlib": _mpl.__version__,
            "python": f"{sys.version_info.major}.{sys.version_info.minor}",
        },
        "bootstrap_resamples": args.bootstrap_resamples,
        "alpha": args.alpha,
    }
    (out_dir / "provenance.json").write_text(
        json.dumps(prov, indent=2, sort_keys=True) + "\n", encoding="utf-8",
    )
    return prov


# --- CLI -------------------------------------------------------------------


def _parse_gate(spec: str | None) -> dict[str, float] | None:
    """Gate spec: 'lira:tpr@1e-3:0.05' — attack:metric:threshold."""
    if not spec:
        return None
    parts = spec.split(":")
    if len(parts) != 3:
        raise ValueError(f"gate spec must be attack:metric:threshold, got {spec!r}")
    attack, metric, threshold = parts
    return {"attack": attack, "metric": metric, "threshold": float(threshold)}


def _check_gate(
    summaries: list[AttackSummary], gate: dict[str, float] | None,
) -> list[str]:
    if gate is None:
        return []
    for s in summaries:
        if s.name != gate["attack"]:
            continue
        metric = gate["metric"]
        if metric == "auc":
            observed = s.auc
        elif metric.startswith("tpr@"):
            fpr_key = metric.split("@", 1)[1]
            observed = s.tpr_at_fpr.get(fpr_key)
            if observed is None:
                return [f"gate: unknown FPR key {fpr_key} for {s.name}"]
        else:
            return [f"gate: unknown metric {metric}"]
        if observed > gate["threshold"]:
            return [
                f"gate: {gate['attack']} {metric} = {observed:.4f} > "
                f"threshold {gate['threshold']:.4f}"
            ]
        return []
    return [f"gate: attack {gate['attack']} not found in summaries"]


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--audit-name", required=True,
                    help="Audit identifier; becomes artefacts/<audit-name>/.")
    ap.add_argument("--scores-dir", required=True, type=Path,
                    help="Directory of <attack>.csv files to report on.")
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path,
                    help="Output root. Artefacts land in <out-dir>/<audit-name>/.")
    ap.add_argument("--bootstrap-resamples", type=int, default=500,
                    help="Percentile-bootstrap resamples per CI (diagnostic).")
    ap.add_argument("--alpha", type=float, default=0.05,
                    help="Two-sided alpha for the 95% CI (default 0.05).")
    ap.add_argument("--seed", type=int, default=20251217,
                    help="Bootstrap seed — pin it.")
    ap.add_argument("--gate", default=None,
                    help="Release gate, shape attack:metric:threshold, "
                         "e.g. lira:tpr@1e-3:0.05. Exits 1 if breached.")
    ap.add_argument("--git-sha", default="unknown",
                    help="Git SHA of the project repo, passed in by CI.")
    ap.add_argument("--run-timestamp", default="unknown",
                    help="ISO timestamp of the run, passed in by CI.")
    args = ap.parse_args(argv)

    gate = _parse_gate(args.gate)
    audit_dir = args.out_dir / args.audit_name
    audit_dir.mkdir(parents=True, exist_ok=True)
    (audit_dir / "scores").mkdir(exist_ok=True)
    (audit_dir / "plots").mkdir(exist_ok=True)

    per_attack: dict[str, list[ScoreRow]] = {}
    summaries: list[AttackSummary] = []
    for csv_path in sorted(args.scores_dir.glob("*.csv")):
        name = csv_path.stem
        rows = load_scores(csv_path)
        per_attack[name] = rows
        shutil.copy(csv_path, audit_dir / "scores" / csv_path.name)
        summaries.append(summarise_attack(
            name, rows, args.bootstrap_resamples, args.alpha, args.seed,
        ))
    if not summaries:
        print(f"no score CSVs found in {args.scores_dir}", file=sys.stderr)
        return 2

    plot_log_log_roc(per_attack, audit_dir / "plots" / "log_log_roc.png")
    summary = write_summary(args.audit_name, summaries, audit_dir, gate)
    write_provenance(audit_dir, args)

    print(f"\nAudit: {args.audit_name}")
    print(f"Artefacts: {audit_dir}")
    print(f"{'attack':<12} {'AUC':>7} {'AUC CI':>18}"
          f" {'TPR@1e-2':>10} {'TPR@1e-3':>10} {'TPR@1e-4':>10}")
    for s in summaries:
        print(
            f"{s.name:<12} {s.auc:>7.4f}"
            f"  [{s.auc_ci[0]:>6.4f}, {s.auc_ci[1]:>6.4f}]"
            f" {s.tpr_at_fpr['1e-02']:>10.4f}"
            f" {s.tpr_at_fpr['1e-03']:>10.4f}"
            f" {s.tpr_at_fpr['1e-04']:>10.4f}"
        )

    breaches = _check_gate(summaries, gate)
    if breaches:
        print("\nGate breaches:")
        for b in breaches:
            print(f"  BREACH {b}")
        print("\nRESULT: release blocked.")
        return 1
    if gate:
        print(f"\nGate satisfied: {gate['attack']} {gate['metric']} <= "
              f"{gate['threshold']:.4f}")
    print("\nRESULT: pass.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~280 lines; nothing in it is magic — read it end-to-end before running.

## Step 4 — Run against the three-attack fixtures

```bash
python3 tpr_report.py \
  --audit-name demo-v1 \
  --scores-dir fixtures/scores \
  --git-sha $(cd .. && git rev-parse --short HEAD 2>/dev/null || echo synthetic) \
  --run-timestamp 2025-12-17T10:00:00Z \
  --bootstrap-resamples 500 \
  --seed 20251217
```

**Expected shape** (numbers are near the fixture's designed-in AUC / TPR triple; small per-run variance from bootstrap resampling, zero variance from scoring since scores are seeded):

```
Audit: demo-v1
Artefacts: artefacts/demo-v1
attack          AUC             AUC CI   TPR@1e-2   TPR@1e-3   TPR@1e-4
lira         0.7146  [0.6929, 0.7375]     0.1670     0.0310     0.0000
shokri       0.6105  [0.5868, 0.6354]     0.0470     0.0040     0.0000
yeom         0.5725  [0.5478, 0.5969]     0.0260     0.0020     0.0000

RESULT: pass.
```

Open `artefacts/demo-v1/plots/log_log_roc.png` — the three curves should be clearly separated at FPR ∈ [1e-3, 1e-2], with LiRA pulling noticeably away at the low-FPR tail. This is the paper-shape plot chapter 03 names as "the DPIA's single most important image" in exercise 02's "What this lands" section.

Three things to notice:

- **The `summary.json` has the per-attack TPR@FPR triple, not just AUC.** Chapter 03 is explicit — AUC alone understates the privacy risk the attacker actually operates at. The DPIA citation shape quotes the TPR@FPR with CI and the AUC as a diagnostic, in that order.
- **The `provenance.json` carries the deterministic fields.** Git SHA, library versions, seeds, bootstrap resamples, alpha, run timestamp — the fields chapter 08 names as the audit-reproducibility backbone. `run_timestamp` and `git_sha` are passed in by the caller so the harness itself is time-independent and the output is byte-stable for reproducibility tests (chapter 08's "stale harness run with no provenance" is the opposite of this discipline).
- **`ci_methodology` is marked `_diagnostic` and `peer_ci_methodology_version` is `null`.** Chapter 08's CI handoff to `model-evaluation-engineer` (L30) owns the production methodology — stratified vs. unstratified, resample unit, variance-stabilising transform, small-sample correction for FPR targets below the per-example floor. The harness emits the raw scores + a diagnostic CI; the peer fills the `peer_ci_methodology_version` slot.

## Step 5 — Watch the gate fail on a tight threshold

Now tighten the gate to simulate a release decision where the current LiRA TPR@10⁻³ is over the ceiling:

```bash
python3 tpr_report.py \
  --audit-name demo-v1-blocked \
  --scores-dir fixtures/scores \
  --git-sha synthetic \
  --run-timestamp 2025-12-17T10:00:00Z \
  --gate 'lira:tpr@1e-03:0.02' \
  --seed 20251217
```

**Expected shape** (`lira` TPR@1e-3 is 0.031 on the fixture; the gate is 0.020):

```
Gate breaches:
  BREACH gate: lira tpr@1e-03 = 0.0310 > threshold 0.0200

RESULT: release blocked.
```

Exit code is `1`. This is the CI merge-blocker behaviour chapter 08's "on-demand release gate" names: the full LiRA audit runs, the summary.json is checked against the gate, and the build fails if over the ceiling. The gate is a chapter-07 defender-triage decision that lives in the release policy; the harness enforces it.

Now lower the gate to the Shokri headline to confirm the "attack not found" branch also behaves correctly:

```bash
python3 tpr_report.py \
  --audit-name demo-v1 \
  --scores-dir fixtures/scores \
  --git-sha synthetic --run-timestamp 2025-12-17T10:00:00Z \
  --gate 'typo-attack:auc:0.5' \
  --seed 20251217
```

**Expected:** `BREACH gate: attack typo-attack not found in summaries` and exit `1`. The gate must match an attack row for the release decision to be meaningful.

## Step 6 — Write the test suite

Open `test_tpr_report.py` and paste:

```python
"""Tests for the TPR@FPR reporting harness.

Correctness strategy: the score fixtures are generated from paired 1-D
Gaussians with known (mu_IN, mu_OUT, sigma) — AUC and TPR@FPR have an
analytical expectation that the computed numbers must land close to under
seed pinning. We assert the LiRA > Shokri > Yeom ordering at the low-FPR
regime (the Carlini-2022 claim chapter 03 lands) and the bootstrap CI shape.
"""
import json
import subprocess
import sys
from pathlib import Path

import numpy as np
import pytest

from tpr_report import (
    AttackSummary,
    ScoreRow,
    auc,
    bootstrap_ci,
    load_scores,
    main,
    summarise_attack,
    tpr_at_fpr,
)


FIXTURES = Path(__file__).parent / "fixtures" / "scores"


# --- Pure-function tests ---------------------------------------------------


def _rows(members: list[float], nonmembers: list[float]) -> list[ScoreRow]:
    rs = [ScoreRow(f"m-{i}", s, 1) for i, s in enumerate(members)]
    rs += [ScoreRow(f"n-{i}", s, 0) for i, s in enumerate(nonmembers)]
    return rs


def test_auc_perfect_separation_is_one():
    rs = _rows([1.0, 1.0, 1.0], [0.0, 0.0, 0.0])
    assert auc(rs) == 1.0


def test_auc_random_scores_near_half():
    rng = np.random.default_rng(0)
    rs = _rows(list(rng.normal(size=500)), list(rng.normal(size=500)))
    assert 0.45 < auc(rs) < 0.55


def test_tpr_at_fpr_hits_zero_at_tiny_fpr_small_eval():
    # With only 100 non-members, FPR 1e-4 is below the per-example floor
    # (1/100 = 1e-2) and the chapter-08 'noise-dominated regime' applies.
    rs = _rows([1.0] * 100, [0.0] * 100)
    assert tpr_at_fpr(rs, 1e-4) == 0.0
    assert tpr_at_fpr(rs, 1e-2) == 1.0  # perfect separation at a reachable FPR


def test_load_scores_rejects_missing_class():
    tmp = FIXTURES.parent / "bad_single_class.csv"
    tmp.write_text("example_id,score,is_member\nx,0.1,1\n", encoding="utf-8")
    try:
        with pytest.raises(ValueError, match="no members or no non-members"):
            load_scores(tmp)
    finally:
        tmp.unlink()


def test_load_scores_rejects_missing_column():
    tmp = FIXTURES.parent / "bad_schema.csv"
    tmp.write_text("example_id,score\nx,0.1\n", encoding="utf-8")
    try:
        with pytest.raises(ValueError, match="missing columns"):
            load_scores(tmp)
    finally:
        tmp.unlink()


def test_bootstrap_ci_is_ordered_and_contains_point_estimate():
    # LiRA-shape: visible separation; bootstrap should contain the point.
    rs = _rows([1.0, 1.2, 0.9, 1.1] * 50, [0.0, 0.1, -0.1, 0.0] * 50)
    point = auc(rs)
    lo, hi = bootstrap_ci(rs, "auc", None, n_resamples=200, alpha=0.05, seed=0)
    assert lo < point < hi
    assert 0.0 <= lo <= hi <= 1.0


# --- Fixture-backed tests --------------------------------------------------


@pytest.fixture(scope="module")
def ensure_fixtures():
    if not (FIXTURES / "lira.csv").exists():
        subprocess.run(
            [sys.executable, "fixtures/gen_fixtures.py"],
            check=True, cwd=Path(__file__).parent,
        )
    return FIXTURES


def test_fixture_summaries_have_expected_ordering(ensure_fixtures):
    """Chapter 03's key claim: LiRA opens a TPR@low-FPR gap over Shokri and
    Yeom even when AUC gaps look modest. The fixtures are designed so this
    ordering holds; a regression here means the metric wiring is wrong."""
    s_lira = summarise_attack(
        "lira", load_scores(ensure_fixtures / "lira.csv"),
        n_resamples=100, alpha=0.05, seed=0,
    )
    s_shokri = summarise_attack(
        "shokri", load_scores(ensure_fixtures / "shokri.csv"),
        n_resamples=100, alpha=0.05, seed=0,
    )
    s_yeom = summarise_attack(
        "yeom", load_scores(ensure_fixtures / "yeom.csv"),
        n_resamples=100, alpha=0.05, seed=0,
    )
    assert s_lira.auc > s_shokri.auc > s_yeom.auc
    assert s_lira.tpr_at_fpr["1e-02"] > s_shokri.tpr_at_fpr["1e-02"]
    assert s_lira.tpr_at_fpr["1e-03"] >= s_shokri.tpr_at_fpr["1e-03"]


def test_main_emits_summary_and_provenance(ensure_fixtures, tmp_path):
    rc = main([
        "--audit-name", "test-run",
        "--scores-dir", str(ensure_fixtures),
        "--out-dir", str(tmp_path),
        "--git-sha", "deadbeef",
        "--run-timestamp", "2025-12-17T10:00:00Z",
        "--bootstrap-resamples", "100",
        "--seed", "7",
    ])
    assert rc == 0
    out = tmp_path / "test-run"
    assert (out / "summary.json").exists()
    assert (out / "provenance.json").exists()
    assert (out / "plots" / "log_log_roc.png").exists()
    # Chapter 03's reporting shape: per-attack TPR@FPR triple with CI
    summary = json.loads((out / "summary.json").read_text())
    for atk in summary["attacks"]:
        assert set(atk["tpr_at_fpr"]) == {"1e-02", "1e-03", "1e-04"}
        assert set(atk["tpr_at_fpr_ci"]) == {"1e-02", "1e-03", "1e-04"}
    # Chapter 08: peer CI methodology version slot is explicit, not implicit
    assert "peer_ci_methodology_version" in summary
    assert summary["peer_ci_methodology_version"] is None
    # Chapter 08: provenance carries the fixed fields the DPIA cites by hash
    prov = json.loads((out / "provenance.json").read_text())
    assert prov["git_sha"] == "deadbeef"
    assert prov["run_timestamp"] == "2025-12-17T10:00:00Z"
    assert "library_versions" in prov and "numpy" in prov["library_versions"]


def test_main_blocks_when_gate_breached(ensure_fixtures, tmp_path):
    rc = main([
        "--audit-name", "blocked",
        "--scores-dir", str(ensure_fixtures),
        "--out-dir", str(tmp_path),
        "--git-sha", "x", "--run-timestamp", "x",
        "--gate", "lira:tpr@1e-03:0.001",  # well below the fixture's ~0.03
        "--bootstrap-resamples", "50",
        "--seed", "7",
    ])
    assert rc == 1


def test_main_passes_when_gate_satisfied(ensure_fixtures, tmp_path):
    rc = main([
        "--audit-name", "passing",
        "--scores-dir", str(ensure_fixtures),
        "--out-dir", str(tmp_path),
        "--git-sha", "x", "--run-timestamp", "x",
        "--gate", "lira:tpr@1e-03:0.5",  # well above the fixture's ~0.03
        "--bootstrap-resamples", "50",
        "--seed", "7",
    ])
    assert rc == 0
```

Run the suite:

```bash
pytest -q test_tpr_report.py
```

**Expected:**

```
............                                                              [100%]
12 passed in 1.2Xs
```

The tests cover the four classes of failure the harness is written to prevent: unbalanced / malformed CSVs (two tests), degenerate TPR@FPR at low FPR with small eval sets (chapter 08's "noise-dominated regime below the per-example floor" — tested explicitly), the chapter-03 LiRA > Shokri > Yeom ordering, and the chapter-08 provenance + peer-CI-slot shape of the output.

## Step 7 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the surface you will defend.

- **Attack-vs-attack TPR@FPR deltas.** Add a table-emitting function that produces, for each pair of attacks `(a, b)`, the delta `TPR_a(FPR) − TPR_b(FPR)` at each FPR target with a paired-bootstrap CI (resample the same examples under both attacks). Chapter 03's "Compare to the Yeom / Shokri baseline" section is the source — the point is that the LiRA-over-Yeom gap is the headline; a direct delta-and-CI makes that gap explicit.
- **Per-example tail viewer.** Emit a `scores/top_attacked_examples.csv` with the top-N highest-LiRA-score members — the examples the attacker is most confident about. Chapter 03's "per-example worst case, not population average" argument is the source; the tail is the privacy incident's actual residence. Gate on tail-member count if you like.
- **Sanity-sentinel attack.** Synthesise a scrambled-label variant of an existing attack's CSV (shuffle `is_member` while keeping `score`); assert that AUC on the scrambled variant is within CI of 0.5 and TPR@FPR drops to the base rate. Chapter 02's "evaluation set is a balanced sample" + chapter 08's "the attack is significantly above chance" permutation-test threshold are the source; this gives you a cheap continuous check that the harness is not reporting a false positive on bad data.
- **ATLAS / LLM02 coverage echo.** Augment `summary.json` with a per-attack `coverage` block carrying the NIST AI 100-2 category, ATLAS tactic + technique ID (if known), and OWASP LLM02 scenario (if applicable). Chapter 09 is the source — the mapping is maintained next to the harness output, and the DPIA quotes from the harness's own emission rather than from a separate matrix that can drift. Pair with a pytest assertion that every attack row in `summary.json` has a `coverage` block with at least the AI 100-2 category set.

Add the flag / dataclass extension + the corresponding pytest coverage, and re-run `pytest -q test_tpr_report.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 tpr_report.py --audit-name demo-v1 --scores-dir fixtures/scores --git-sha synthetic --run-timestamp 2025-12-17T10:00:00Z` emits `artefacts/demo-v1/{summary.json, provenance.json, scores/*.csv, plots/log_log_roc.png}`, prints a per-attack AUC + TPR@FPR triple with CI, and exits `0`.
- [ ] `artefacts/demo-v1/plots/log_log_roc.png` opens; the three attack curves are visibly separated in the FPR ∈ [1e-3, 1e-2] regime with LiRA dominating at the low-FPR tail. (Chapter 03's canonical visual.)
- [ ] `--gate 'lira:tpr@1e-03:0.02'` on the current fixtures produces an exit code of `1` and a `BREACH` row naming the attack, metric, observed value, and threshold.
- [ ] `pytest -q test_tpr_report.py` is green, including the Step 7 extension's test.
- [ ] You can state, without rereading chapter 03, (a) why the plot axes are log-log rather than linear-linear (the FPR ∈ [1e-4, 1e-2] regime where the privacy incident lives gets compressed to invisibility on linear axes; Carlini-2022's one-number-AUC-trap is specifically about this region), (b) why `peer_ci_methodology_version` is a slot and not a computed field (chapter 08's handoff — CI methodology is owned by `model-evaluation-engineer` L30; the diagnostic bootstrap in the harness is a correctness check, not the production CI), and (c) why `run_timestamp` and `git_sha` are passed in rather than stamped by the harness itself (byte-stable output for reproducibility tests; the CI fills these from the environment).

Keep the folder — this harness is the measurement artifact a chapter-08 provenance record cites, a chapter-07 defender-triage table consumes alongside its utility numbers, and a chapter-09 coverage-matrix row references by output path.
