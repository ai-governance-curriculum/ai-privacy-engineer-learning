# Lab 02 — Confident-GNMax PATE Aggregator Simulator and Data-Independent ε Trace

**Duration:** ~70 minutes · **Primary chapters:** 06 (secondary: 02, 09) · **Output:** a runnable Python CLI + a committed pytest suite + a per-query trace of the PATE aggregator under synthetic teacher vote distributions

## Objective

Chapter 06's whole engineering story is the aggregator: teachers are trained non-privately, the **privacy cost is entirely in the aggregator**, and Confident-GNMax is the production default. The two things a release-package author has to defend are (1) what the aggregator *does* on every query (threshold check → noisy argmax → abstain, with σ₁ and σ₂ pinned in a config and never changed mid-run) and (2) how it composes to the (ε, δ) number the release quotes — with the subtlety that the **data-independent analysis is the one you can audit directly**, while the **data-dependent analysis is a tighter number whose release itself requires a smoothed-sensitivity DP overhead** (chapter 06's "privacy analysis — data-dependent vs data-independent" section).

This lab builds the aggregator plus the data-independent ε trace — the piece a reviewer asks to see first because it is the *correct, loose* bound that bounds every data-dependent claim from above. Specifically you will:

- Generate synthetic **teacher vote vectors** for a `k`-teacher ensemble with a mix of consensus and disagreement queries (chapter 06's "teacher construction" guidance: 50 to 250 teachers for a 50k-example sensitive dataset).
- Implement **Confident-GNMax**: noisy threshold check at σ₁ on `max(v(x))`, then noisy argmax at σ₂ if the check passes; else abstain and pay only the threshold-check cost (chapter 06's "the production aggregator" section).
- Track the **abstention rate** and the **labelled-subset size** — chapter 06's warning that "at small ε budgets the labelled set may be tiny" is the engineering trap this trace surfaces.
- Compute a **data-independent RDP trace** of the composed aggregator using Opacus's `RDPAccountant` (the Gaussian mechanism's RDP curve is known analytically; both the threshold check and the argmax noise are Gaussian mechanisms of sensitivity 1 under the add-or-remove-one-teacher neighbouring relation — chapter 06's data-independent framing).
- Emit a **chapter-09-shaped release schema** for the PATE release — mechanism parameters, per-query vote-distribution histogram (shape, not values, to preserve chapter-06's data-dependent-release discipline even though we quote data-independent only), abstention rate, labelled subset size, data-independent (ε, δ) at target δ.

This lab is **not** a replacement for exercise 05 (which builds the full PATE pipeline including teachers, student, and the data-dependent Papernot-Song accountant from the `tensorflow/privacy/research/pate_2018` reference). Exercise 05 is the full training pipeline; this lab is the aggregator-and-accounting slice with synthetic vote vectors. Running this lab first clarifies what the aggregator does and what its data-independent cost looks like before you bring the teachers and the student into the picture.

Nothing here trains a model. Teacher votes are drawn from a mixture of consensus and disagreement distributions, chosen so the test assertions can check the aggregator's abstention logic and the RDP cost against closed-form expectations.

## Prerequisites

- Chapter 06 (PATE ensembles — the pipeline, Confident-GNMax, data-dependent vs data-independent analysis, the seven engineering failure modes) read.
- Chapter 02 (accountants, cross-check discipline, sensitivity-assumption trap) read for the RDP accountant background.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `numpy`, `opacus`, and `pytest`:

  ```bash
  pip install numpy 'opacus>=1.5.0' pytest
  ```

  We use Opacus's `RDPAccountant` because chapter 02 names it as the RDP implementation the Opacus / TF-Privacy / Google-DP ecosystem converges on, and the data-independent PATE cost is a composition of Gaussian mechanisms that RDP handles analytically.
- A scratch folder — this lab writes about ~300 lines of Python plus a handful of JSON fixtures.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-pate-aggregator/{artefacts,fixtures} && cd lab02-pate-aggregator
touch pate_aggregator.py test_pate_aggregator.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `pate_aggregator.py`, `test_pate_aggregator.py`.

## Step 2 — Author the aggregator

Open `pate_aggregator.py`. The file has four sections: the config dataclass, the synthetic-vote generator, the Confident-GNMax implementation, and the data-independent RDP accountant. Paste:

```python
"""Confident-GNMax PATE aggregator simulator — chapter 06 engineering slice.

This file implements the aggregator and the data-independent RDP trace
only. The data-dependent Papernot-Song 2018 accountant and the smoothed-
sensitivity DP overhead are referenced in comments; they live in
exercise 05's full PATE pipeline (research-grade accountant from
tensorflow/privacy/research/pate_2018).

Threat model: teachers are trained non-privately on disjoint shards.
The aggregator is the DP mechanism; its privacy is w.r.t. the
'add-or-remove one teacher's vote' neighbouring relation, which is
the chapter-06 default. If your neighbouring relation is at the
record level (a single record flipping one teacher's shard model's
vote), the sensitivity argument changes and so does the RDP curve.
"""
from __future__ import annotations

import argparse
import json
import sys
from dataclasses import asdict, dataclass, field
from pathlib import Path

import numpy as np
from opacus.accountants import RDPAccountant


# --- Config ---------------------------------------------------------------


@dataclass(frozen=True)
class PATEConfig:
    """Chapter 06: 'The aggregator's threshold T and noise sigma_1, sigma_2
    must be fixed before any query is issued. Changing them based on
    observed vote distributions is adaptive, and the accountant's
    assumption is violated. Pin them in a config and lock the config for
    the run.'
    """
    n_teachers: int          # k — size of the ensemble
    n_classes: int           # C
    threshold: float         # T — the Confident-GNMax threshold on max(v)
    sigma_threshold: float   # sigma_1 — noise on the threshold check
    sigma_argmax: float      # sigma_2 — noise on the argmax step
    target_delta: float      # delta for the final (eps, delta) claim
    seed: int                # noise seed; pinned per chapter-09 audit log


# --- Synthetic vote generator --------------------------------------------


def generate_votes(
    n_queries: int, cfg: PATEConfig, consensus_fraction: float, seed: int,
) -> np.ndarray:
    """Draw synthetic teacher vote vectors for `n_queries` public inputs.

    Chapter 06's 'teacher construction' section: a sensible PATE
    deployment has teacher agreement around 60-80% on well-labelled
    examples. We simulate that with a mixture:

      - `consensus_fraction` of queries: one class gets ~90% of votes
        (easy / consensus examples).
      - the rest: votes spread roughly uniformly across the top 2-3 classes
        (hard / disagreement examples; the Confident-GNMax threshold
        should reject these).

    Returns an (n_queries, n_classes) integer array where row i's entries
    sum to n_teachers.
    """
    rng = np.random.default_rng(seed)
    out = np.zeros((n_queries, cfg.n_classes), dtype=np.int64)
    for i in range(n_queries):
        is_consensus = rng.random() < consensus_fraction
        winner = rng.integers(0, cfg.n_classes)
        if is_consensus:
            p = np.full(cfg.n_classes, 0.02)
            p[winner] = 1.0 - 0.02 * (cfg.n_classes - 1)
        else:
            # Spread across 3 classes near-uniformly — no clear plurality
            p = np.full(cfg.n_classes, 0.02)
            idxs = rng.choice(cfg.n_classes, size=3, replace=False)
            p[idxs] = (1.0 - 0.02 * (cfg.n_classes - 3)) / 3
        out[i] = rng.multinomial(cfg.n_teachers, p / p.sum())
    return out


# --- Confident-GNMax ------------------------------------------------------


@dataclass
class QueryOutcome:
    query_idx: int
    labelled: bool               # False if abstained
    label: int                   # -1 if abstained
    noisy_max: float
    passed_threshold: bool
    vote_entropy: float          # shape-only diagnostic; not a per-vote release


def confident_gnmax_step(
    votes: np.ndarray, cfg: PATEConfig, rng: np.random.Generator, idx: int,
) -> QueryOutcome:
    """Chapter 06 'Confident-GNMax — the production aggregator'.

    Step 1 (threshold check):
        noisy_max = max(v) + N(0, sigma_1^2)
        if noisy_max <= threshold: abstain, pay only the threshold-check
                                    privacy cost.

    Step 2 (if threshold passed):
        add N(0, sigma_2^2) per class, return argmax.

    Diagnostics:
        vote_entropy is a shape-only summary (the distribution of entropy
        across queries informs the data-dependent analysis in exercise
        05, but releasing per-query vote values would be the chapter-06
        'data-dependent epsilon released without smoothed-sensitivity
        overhead' failure mode #4).
    """
    v = votes[idx]
    noise_1 = rng.normal(0.0, cfg.sigma_threshold)
    noisy_max = float(v.max()) + float(noise_1)
    if noisy_max <= cfg.threshold:
        return QueryOutcome(
            query_idx=idx, labelled=False, label=-1,
            noisy_max=noisy_max, passed_threshold=False,
            vote_entropy=_entropy(v),
        )
    noise_2 = rng.normal(0.0, cfg.sigma_argmax, size=cfg.n_classes)
    noisy_v = v.astype(np.float64) + noise_2
    return QueryOutcome(
        query_idx=idx, labelled=True, label=int(np.argmax(noisy_v)),
        noisy_max=noisy_max, passed_threshold=True,
        vote_entropy=_entropy(v),
    )


def _entropy(v: np.ndarray) -> float:
    total = v.sum()
    if total == 0:
        return 0.0
    p = v / total
    with np.errstate(divide="ignore", invalid="ignore"):
        logs = np.where(p > 0, np.log(p), 0.0)
    return float(-(p * logs).sum())


# --- Data-independent RDP trace -------------------------------------------


def data_independent_rdp_epsilon(
    outcomes: list[QueryOutcome], cfg: PATEConfig,
) -> float:
    """Chapter 06 'data-independent analysis':

      - Every query pays the threshold-check Gaussian mechanism at
        sigma_1 (sensitivity = 1 under 'add-or-remove one teacher').
      - Queries that pass the threshold additionally pay the argmax
        Gaussian mechanism at sigma_2 (sensitivity = 1 in the argmax's
        L2 sense; conservative upper bound).

    We compose the two Gaussian mechanisms via Opacus's RDPAccountant
    using sample_rate = 1.0 (every query is included; no subsampling
    amplification — chapter 02's note that subsampling amplifies privacy
    by itself does not apply to PATE queries as modelled here).

    This bound is *correct but loose*. The data-dependent bound from
    Papernot-Song 2018 is tighter on consensus queries but requires the
    smoothed-sensitivity DP overhead (chapter 06); that accountant lives
    in exercise 05's full pipeline.
    """
    acct = RDPAccountant()
    q = 1.0
    for o in outcomes:
        acct.step(noise_multiplier=cfg.sigma_threshold, sample_rate=q)
        if o.passed_threshold:
            acct.step(noise_multiplier=cfg.sigma_argmax, sample_rate=q)
    return float(acct.get_epsilon(delta=cfg.target_delta))


# --- Release emitter ------------------------------------------------------


def emit_release_schema(
    out_dir: Path, run_id: str, cfg: PATEConfig,
    outcomes: list[QueryOutcome], data_indep_eps: float,
    git_sha: str, run_timestamp: str,
) -> dict:
    """Chapter 09 PATE-flavoured release schema (adapted from chapter 09's
    'for non-DP-SGD mechanisms, adapt the field names but keep the schema
    spirit: mechanism + params + accountant + cross-check + per-step
    trace + sanity checks')."""
    labelled = [o for o in outcomes if o.labelled]
    abstentions = [o for o in outcomes if not o.labelled]
    data = {
        "run_id": run_id,
        "git_sha_of_pipeline_code": git_sha,
        "run_timestamp": run_timestamp,
        "mechanism": "pate_confident_gnmax",
        "aggregator_params": {
            "n_teachers": cfg.n_teachers,
            "n_classes": cfg.n_classes,
            "threshold_T": cfg.threshold,
            "sigma_threshold": cfg.sigma_threshold,
            "sigma_argmax": cfg.sigma_argmax,
        },
        "accountant": {
            "name": "RDPAccountant",
            "analysis": "data_independent",
            "library": "opacus",
            "tightness_note": (
                "Data-independent composition of per-query Gaussian "
                "mechanisms. Loose upper bound on the data-dependent "
                "Papernot-Song 2018 accountant; data-dependent trace "
                "requires the smoothed-sensitivity DP overhead and "
                "lives in exercise 05."
            ),
        },
        "neighbouring_relation": "add_or_remove_one_teacher_vote",
        "granularity": "teacher_level",
        "n_queries_issued": len(outcomes),
        "n_queries_labelled": len(labelled),
        "n_queries_abstained": len(abstentions),
        "abstention_rate": len(abstentions) / max(1, len(outcomes)),
        "final_claim": {
            "epsilon": data_indep_eps,
            "delta": cfg.target_delta,
            "analysis": "data_independent",
        },
        "vote_entropy_quartiles": _quartiles([o.vote_entropy for o in outcomes]),
    }
    (out_dir / "pate-release.json").write_text(
        json.dumps(data, indent=2, sort_keys=True) + "\n", encoding="utf-8",
    )
    # Per-query trace — labelled set is the output the student trains on
    labels_csv = out_dir / "labelled_queries.csv"
    with labels_csv.open("w", encoding="utf-8") as f:
        f.write("query_idx,label,noisy_max\n")
        for o in labelled:
            f.write(f"{o.query_idx},{o.label},{o.noisy_max:.4f}\n")
    return data


def _quartiles(xs: list[float]) -> list[float]:
    if not xs:
        return [0.0, 0.0, 0.0, 0.0, 0.0]
    a = np.array(xs)
    return [float(np.min(a)), float(np.quantile(a, 0.25)),
            float(np.median(a)), float(np.quantile(a, 0.75)),
            float(np.max(a))]


# --- CLI ------------------------------------------------------------------


def run(cfg: PATEConfig, votes: np.ndarray) -> list[QueryOutcome]:
    rng = np.random.default_rng(cfg.seed)
    outcomes: list[QueryOutcome] = []
    for i in range(votes.shape[0]):
        outcomes.append(confident_gnmax_step(votes, cfg, rng, i))
    return outcomes


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--run-id", required=True)
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument("--n-teachers", type=int, default=100)
    ap.add_argument("--n-classes", type=int, default=10)
    ap.add_argument("--n-queries", type=int, default=1000)
    ap.add_argument("--consensus-fraction", type=float, default=0.75,
                    help="Fraction of queries with high teacher agreement.")
    ap.add_argument("--threshold", type=float, default=80.0,
                    help="Chapter 06: T in max(v) + N(0, sigma_1^2) > T. "
                         "Typical: ~80% of n_teachers.")
    ap.add_argument("--sigma-threshold", type=float, default=50.0,
                    help="sigma_1 in Confident-GNMax; typically >= sigma_argmax.")
    ap.add_argument("--sigma-argmax", type=float, default=20.0,
                    help="sigma_2 in Confident-GNMax; smaller than sigma_1.")
    ap.add_argument("--target-delta", type=float, default=1e-6)
    ap.add_argument("--seed", type=int, default=20261218)
    ap.add_argument("--vote-seed", type=int, default=99)
    ap.add_argument("--git-sha", default="unknown")
    ap.add_argument("--run-timestamp", default="unknown")
    args = ap.parse_args(argv)

    cfg = PATEConfig(
        n_teachers=args.n_teachers, n_classes=args.n_classes,
        threshold=args.threshold,
        sigma_threshold=args.sigma_threshold, sigma_argmax=args.sigma_argmax,
        target_delta=args.target_delta, seed=args.seed,
    )
    votes = generate_votes(
        args.n_queries, cfg, args.consensus_fraction, args.vote_seed,
    )
    outcomes = run(cfg, votes)
    eps = data_independent_rdp_epsilon(outcomes, cfg)

    out = args.out_dir / args.run_id
    out.mkdir(parents=True, exist_ok=True)
    data = emit_release_schema(
        out, args.run_id, cfg, outcomes, eps,
        args.git_sha, args.run_timestamp,
    )

    print(f"Run: {args.run_id}")
    print(f"Artefacts: {out}")
    print(f"Aggregator params: k={cfg.n_teachers}, C={cfg.n_classes}, "
          f"T={cfg.threshold}, sigma_1={cfg.sigma_threshold}, "
          f"sigma_2={cfg.sigma_argmax}")
    print(f"Queries issued:    {data['n_queries_issued']}")
    print(f"Queries labelled:  {data['n_queries_labelled']}")
    print(f"Queries abstained: {data['n_queries_abstained']} "
          f"({data['abstention_rate']:.1%})")
    print(f"\nData-independent (eps, delta) = "
          f"({data['final_claim']['epsilon']:.4f}, {cfg.target_delta:.1e})")
    print(f"Vote-entropy quartiles [min, Q1, med, Q3, max]: "
          f"{[f'{x:.3f}' for x in data['vote_entropy_quartiles']]}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~290 lines; every section has a chapter-06 comment pointer.

## Step 3 — Run with chapter-06-shaped defaults

Chapter 06 recommends 50–250 teachers for a 50k-example sensitive dataset and a Confident-GNMax threshold around 80 % of `n_teachers` with σ₁ ≥ σ₂. The default CLI uses `k = 100`, `C = 10`, `T = 80`, `σ₁ = 50`, `σ₂ = 20`, 1000 public-pool queries, 75 % consensus fraction:

```bash
python3 pate_aggregator.py \
  --run-id pate-k100-c10-moderate-noise \
  --git-sha synthetic \
  --run-timestamp 2026-12-18T10:00:00Z
```

**Expected shape** (numbers depend on the vote seed; ε should land in the single-digit range for 1000 queries at these noise scales):

```
Run: pate-k100-c10-moderate-noise
Artefacts: artefacts/pate-k100-c10-moderate-noise
Aggregator params: k=100, C=10, T=80.0, sigma_1=50.0, sigma_2=20.0
Queries issued:    1000
Queries labelled:  ~750
Queries abstained: ~250 (~25%)

Data-independent (eps, delta) = (X.XXXX, 1.0e-06)
Vote-entropy quartiles [min, Q1, med, Q3, max]: [...]
```

Open `artefacts/pate-k100-c10-moderate-noise/pate-release.json` — the file should land in the chapter-09 release schema adapted for PATE. Note three things:

- **`neighbouring_relation` is `add_or_remove_one_teacher_vote`.** Chapter 06 and chapter 01 together: the PATE aggregator is DP w.r.t. a change of *one teacher's vote*, which is a different neighbouring relation than DP-SGD's "one record". If your PATE deployment's privacy unit is "user" or "record", the group-privacy amplification (chapter 01) kicks in and must be stated in the release package.
- **`accountant.analysis` is `data_independent`.** Chapter 06: the data-dependent analysis is tighter but requires the smoothed-sensitivity DP overhead; the data-independent number is the *loose, correct* upper bound you can report without additional machinery. This is the bound this lab computes; exercise 05 is where the tighter data-dependent number comes in.
- **`vote_entropy_quartiles` is a *shape* summary, not per-query values.** Chapter 06's failure mode #4 ("data-dependent ε released without smoothed-sensitivity overhead") is about leaking the per-query vote distribution; quartile summaries of a per-query diagnostic are the compromise — enough information to characterise the ensemble's agreement without releasing per-query values.

The `labelled_queries.csv` is the student's training set (chapter 06's "student training" section: the student trains on the labelled public pool with the aggregator's noisy labels).

## Step 4 — Vary σ and watch the privacy-utility trade-off

Chapter 06's whole story is the trade-off: smaller σ gives better accuracy on easy queries at a higher per-query privacy cost; larger σ pays less privacy per query but abstains more often. Run two more configs to trace the curve.

**Low noise** (small σ, large labelled set, large ε):

```bash
python3 pate_aggregator.py \
  --run-id pate-low-noise \
  --sigma-threshold 10.0 --sigma-argmax 5.0 \
  --git-sha synthetic --run-timestamp 2026-12-18T10:00:00Z
```

**High noise** (large σ, small labelled set, small ε):

```bash
python3 pate_aggregator.py \
  --run-id pate-high-noise \
  --sigma-threshold 150.0 --sigma-argmax 60.0 \
  --git-sha synthetic --run-timestamp 2026-12-18T10:00:00Z
```

Open the three `pate-release.json` files and skim the final rows:

| Run | σ₁ | σ₂ | Labelled | Abstention | ε (data-indep.) |
|---|---|---|---|---|---|
| pate-low-noise | 10 | 5 | ~1000 | ~0% | large (tens) |
| pate-k100-c10-moderate-noise | 50 | 20 | ~750 | ~25% | moderate |
| pate-high-noise | 150 | 60 | small | high | small |

The utility-privacy frontier chapter 06 describes is visible directly in the JSON. The release-package author picks a point on this curve using the same chapter-05 defence narrative they would use for DP-SGD — the utility sweep, the empirical corroboration, the anchor comparison. The difference is the *mechanism*; the defence shape is identical.

## Step 5 — Watch the abstention-rate warning when σ is too large

Push σ further and watch the student-usability failure mode from chapter 06 ("the labelled set may be tiny at small ε budgets ... if the labelled set is too small to produce a usable student, you either need (a) more public data to label, (b) a looser privacy budget, or (c) switch to DP-SGD on the sensitive data directly"):

```bash
python3 pate_aggregator.py \
  --run-id pate-abstention-pathology \
  --consensus-fraction 0.4 \
  --sigma-threshold 200.0 --sigma-argmax 100.0 \
  --git-sha synthetic --run-timestamp 2026-12-18T10:00:00Z
```

**Expected:** abstention rate ≥ 80 %. The ε is small but the labelled set is ~200 of 1000 — which, at 10 classes, may be fewer than 20 labelled examples per class. The chapter's rule of thumb fails here; the release package would have to either acknowledge the student is unusable or switch mechanism. A release package that quotes a small ε from a run like this *without* reporting the labelled-set size and the student's test accuracy is incomplete.

## Step 6 — Write the test suite

Open `test_pate_aggregator.py` and paste:

```python
"""Tests for the Confident-GNMax aggregator and data-independent accounting.

Correctness strategy: the aggregator has three observable contracts —
(1) abstention when max(v) + N(0, sigma_1^2) stays below T,
(2) label assignment from argmax(v + N(0, sigma_2^2)) when the threshold
    passes,
(3) data-independent epsilon that is monotone in the right directions
    (more queries -> more epsilon; more noise -> less epsilon).
We also test that mid-run config mutation is not supported (chapter 06
failure mode #5 — pinned config is a hard invariant).
"""
import json

import numpy as np
import pytest

from pate_aggregator import (
    PATEConfig,
    QueryOutcome,
    confident_gnmax_step,
    data_independent_rdp_epsilon,
    generate_votes,
    main,
    run,
)


def _cfg(**overrides) -> PATEConfig:
    base = dict(
        n_teachers=100, n_classes=10,
        threshold=80.0, sigma_threshold=50.0, sigma_argmax=20.0,
        target_delta=1e-6, seed=0,
    )
    base.update(overrides)
    return PATEConfig(**base)


# --- Aggregator contract --------------------------------------------------


def test_consensus_query_usually_passes_threshold_at_moderate_noise():
    """Chapter 06: when 90% of teachers agree, the threshold check should
    pass in the median across many realisations of the noise."""
    cfg = _cfg(threshold=50.0, sigma_threshold=10.0)
    v = np.zeros((1, cfg.n_classes), dtype=np.int64)
    v[0, 3] = 90
    v[0, 0] = 2; v[0, 1] = 3; v[0, 2] = 5     # noise across the rest
    rng = np.random.default_rng(7)
    n_pass = sum(
        confident_gnmax_step(v, cfg, rng, 0).passed_threshold
        for _ in range(100)
    )
    assert n_pass > 90, (
        f"consensus (max=90, T=50, sigma_1=10) passed only {n_pass}/100 — "
        f"expected > 90; something is miswired"
    )


def test_disagreement_query_usually_abstains_at_high_threshold():
    """Chapter 06: a flat-vote query at a high threshold should abstain
    most of the time."""
    cfg = _cfg(threshold=50.0, sigma_threshold=10.0)
    v = np.zeros((1, cfg.n_classes), dtype=np.int64)
    # 3 classes with ~33 votes each — plurality but not above T=50
    v[0, 0] = 34; v[0, 1] = 33; v[0, 2] = 33
    rng = np.random.default_rng(7)
    n_abstain = sum(
        not confident_gnmax_step(v, cfg, rng, 0).passed_threshold
        for _ in range(100)
    )
    assert n_abstain > 90, (
        f"disagreement (max=34, T=50, sigma_1=10) passed threshold "
        f"{100 - n_abstain}/100 — expected most to abstain"
    )


def test_labelled_outcome_carries_label_abstained_does_not():
    cfg = _cfg(threshold=50.0, sigma_threshold=5.0, sigma_argmax=5.0)
    rng = np.random.default_rng(7)
    strong = np.zeros((1, cfg.n_classes), dtype=np.int64)
    strong[0, 4] = 90
    o = confident_gnmax_step(strong, cfg, rng, 0)
    assert o.labelled
    assert o.label >= 0 and o.label < cfg.n_classes

    cfg_noop = _cfg(threshold=99999.0, sigma_threshold=1.0, sigma_argmax=1.0)
    o2 = confident_gnmax_step(strong, cfg_noop, rng, 0)
    assert not o2.labelled
    assert o2.label == -1


# --- Accountant invariants ------------------------------------------------


def test_epsilon_is_monotonic_in_n_queries():
    """Chapter 02 invariant: more compositions -> more epsilon."""
    cfg = _cfg()
    votes = generate_votes(200, cfg, consensus_fraction=0.75, seed=7)
    outcomes_100 = run(cfg, votes[:100])
    outcomes_200 = run(cfg, votes)
    eps_100 = data_independent_rdp_epsilon(outcomes_100, cfg)
    eps_200 = data_independent_rdp_epsilon(outcomes_200, cfg)
    assert eps_100 < eps_200


def test_epsilon_is_non_increasing_in_sigma():
    """Chapter 02 invariant: more noise -> less epsilon."""
    cfg_low = _cfg(sigma_threshold=20.0, sigma_argmax=10.0)
    cfg_high = _cfg(sigma_threshold=100.0, sigma_argmax=50.0)
    # Same votes to isolate the sigma effect
    votes = generate_votes(200, cfg_low, consensus_fraction=0.75, seed=7)
    o_low = run(cfg_low, votes)
    o_high = run(cfg_high, votes)
    eps_low = data_independent_rdp_epsilon(o_low, cfg_low)
    eps_high = data_independent_rdp_epsilon(o_high, cfg_high)
    assert eps_high < eps_low, (
        f"larger sigma must give smaller eps; got eps_low={eps_low:.4f}, "
        f"eps_high={eps_high:.4f}"
    )


def test_abstention_reduces_cost_vs_all_labelled():
    """Chapter 06: Confident-GNMax's whole point — abstaining on hard
    queries pays only the threshold-check cost, which is strictly less
    than the full argmax cost. If all queries pass the threshold, eps is
    larger than when a non-trivial fraction abstain, at the same
    (sigma_1, sigma_2)."""
    cfg = _cfg(threshold=50.0, sigma_threshold=30.0, sigma_argmax=10.0)
    # 'All labelled' — every outcome has passed_threshold=True
    all_labelled = [
        QueryOutcome(i, True, 0, 100.0, True, 0.0) for i in range(200)
    ]
    # Mixed — half abstain
    mixed = [
        QueryOutcome(i, (i % 2 == 0), 0, 100.0, (i % 2 == 0), 0.0)
        for i in range(200)
    ]
    eps_all = data_independent_rdp_epsilon(all_labelled, cfg)
    eps_mixed = data_independent_rdp_epsilon(mixed, cfg)
    assert eps_mixed < eps_all


# --- CLI shape ------------------------------------------------------------


def test_main_emits_release_schema(tmp_path):
    rc = main([
        "--run-id", "test-shape",
        "--out-dir", str(tmp_path),
        "--n-queries", "50",
        "--git-sha", "deadbeef",
        "--run-timestamp", "2026-12-18T10:00:00Z",
    ])
    assert rc == 0
    out = tmp_path / "test-shape"
    data = json.loads((out / "pate-release.json").read_text())
    for key in [
        "run_id", "mechanism", "aggregator_params", "accountant",
        "neighbouring_relation", "granularity",
        "n_queries_issued", "n_queries_labelled", "n_queries_abstained",
        "abstention_rate", "final_claim", "vote_entropy_quartiles",
    ]:
        assert key in data
    assert data["mechanism"] == "pate_confident_gnmax"
    assert data["accountant"]["analysis"] == "data_independent"
    assert set(data["final_claim"]) == {"epsilon", "delta", "analysis"}
    # Labelled + abstained = issued
    assert (
        data["n_queries_labelled"] + data["n_queries_abstained"]
        == data["n_queries_issued"]
    )
    assert (out / "labelled_queries.csv").exists()


def test_config_is_frozen_mid_run(tmp_path):
    """Chapter 06 failure mode #5: 'The aggregator's threshold T and
    noise sigma_1, sigma_2 must be fixed before any query is issued.
    Changing them based on observed vote distributions is adaptive, and
    the accountant's assumption is violated.' We enforce this at the type
    level via @dataclass(frozen=True)."""
    cfg = _cfg()
    with pytest.raises((AttributeError, Exception)):
        cfg.threshold = 1.0  # type: ignore[misc]
```

Run the suite:

```bash
pytest -q test_pate_aggregator.py
```

**Expected:** all tests pass in under ~15 seconds. The suite covers the three aggregator contracts (consensus-passes, disagreement-abstains, outcome-label-vs-abstention), the three accountant invariants (monotone in T, monotone in σ, abstention reduces cost), the chapter-09 schema shape, and the chapter-06 failure-mode-#5 pinned-config invariant.

## Step 7 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the release you will defend.

- **Group-privacy upper bound for record-level claims.** If the PATE deployment's privacy unit is "record" and each teacher's shard contains `m` records (so one record change can flip one teacher's vote), the record-level ε is roughly `m × teacher-level ε` by the group-privacy transform (chapter 01's "group privacy" vocabulary, chapter 06's "if your privacy unit is 'user' and a user has k records, standard PATE record-level partitioning does *not* provide user-level DP; you need to partition by user. Or pay a group-privacy amplification in the final (ε, δ) report."). Add a `record_level_epsilon_upper_bound` field computed as `m × data_indep_eps` with an `m_source` note. Chapter 06's "how do you partition?" paragraph is the source for the `m` reasoning.
- **Shape-only per-query diagnostic export.** Emit a `vote_entropy_histogram.json` with a coarse histogram (10 bins, counts per bin — no vote values) that supports exercise 05's data-dependent analysis without leaking per-query distributions. Chapter 06's failure mode #4 ("data-dependent ε released without smoothed-sensitivity overhead") is the source: the data-independent release can show *shape* summaries without being the data-dependent release.
- **Disagreement diagnostic for the PATE-vs-DP-SGD decision.** Chapter 06: "A diagnostic you can run before committing to PATE: train 10 teachers on 10 random shards of the sensitive data; measure the teacher-agreement rate on a held-out validation set. If agreement is above ~75 %, PATE will likely work; below, DP-SGD is a safer bet." Compute an *ensemble agreement rate* (fraction of queries where the modal class has ≥ 75 % of the vote) from the generated votes and emit it in the release schema. Add a test that at `consensus_fraction = 0.75` the agreement rate lands near 75 %.
- **Partition-disjointness attestation.** Chapter 06's failure mode #1 ("partition leakage") and #2 ("teacher data overlap") are both about disjointness assumptions on the sensitive-data shards and the public pool. Add a function that takes a list of (teacher_id, record_hashes) tuples and asserts (a) no two teacher shards share a hash and (b) no public-pool hash appears in any teacher shard. Emit a pass/fail attestation into `pate-release.json`. Chapter 06's "the attestation: a provable disjointness check between teacher shards and the public pool" is the source line.

Add the extension + a corresponding pytest coverage, and re-run `pytest -q test_pate_aggregator.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 pate_aggregator.py --run-id pate-k100-c10-moderate-noise --git-sha synthetic --run-timestamp 2026-12-18T10:00:00Z` emits `artefacts/pate-k100-c10-moderate-noise/pate-release.json` and `labelled_queries.csv`, prints per-query counts and the data-independent (ε, δ), and exits `0`.
- [ ] The three runs from Step 4 (low / moderate / high noise) produce a visible utility-privacy trade-off: smaller σ gives more labelled queries and larger ε; larger σ gives fewer labelled queries and smaller ε.
- [ ] The Step 5 pathological run produces an abstention rate ≥ 80 % and demonstrates chapter 06's "labelled set too small — switch to DP-SGD or raise budget" warning as a visible failure mode.
- [ ] `pytest -q test_pate_aggregator.py` is green, including the Step 7 extension's test.
- [ ] You can state, without rereading chapter 06, (a) why the data-independent analysis is quoted in this lab rather than the tighter data-dependent one (the data-dependent cost depends on the vote values and releasing it requires the smoothed-sensitivity DP overhead from Papernot-Song 2018 — a separate accountant that lives in exercise 05), (b) why `threshold`, `sigma_threshold`, and `sigma_argmax` live in a `frozen=True` dataclass (chapter 06 failure mode #5 — pinned config is a hard invariant; adaptive change mid-run breaks the accountant's assumption), and (c) why `neighbouring_relation = add_or_remove_one_teacher_vote` is the right default here and what changes if the deployment's privacy unit is record-level or user-level (group-privacy amplification applies; the release package quotes the amplified ε and names the unit — chapter 01 and chapter 06 agree on this discipline).

Keep the folder — this aggregator is the mechanism piece exercise 05's full PATE pipeline composes with a teacher-training stage, a student-training stage, and the data-dependent Papernot-Song accountant; the release schema it emits slots directly into chapter 09's six-file release-package layout.
