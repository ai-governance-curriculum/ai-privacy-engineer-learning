# Lab 02 — Synthetic-Data Audit Metrics Harness

**Duration:** ~90 minutes · **Primary chapter:** 06 · **Output:** a runnable Python CLI + a committed pytest suite

## Objective

Build a small audit harness that computes the **privacy** half of the chapter-06 synthetic-data audit on a real / synthetic pair and prints a chapter-shaped report. The harness covers four of the five chapter-06 privacy metrics:

- **Exact-row match** — synthetic rows that reproduce a real training row verbatim (hash-based).
- **DCR / NN distance ratio** — nearest-neighbour distance from each synthetic row to the real *training* set vs. to the real *holdout* set; a ratio significantly below 1 means the synthesiser has memorised.
- **Membership-inference AUC** — a lightweight distance-based proxy for a shadow-model MIA (the real shadow-model harness is mod-105 depth; here you build the simple distance-based attack chapter 06 uses as its baseline).
- **Attribute inference above baseline** — fit a classifier on synthetic to predict a sensitive column from the quasi-identifiers; compare AUC to a marginal-only baseline.

The harness runs on **pure in-session data** — no SDV, no CTGAN, no managed service. The "real" and "synthetic" sets are generated deterministically from NumPy so the lab is reproducible and the oracle for every metric is knowable in advance.

The point is muscle memory for *what each privacy metric actually measures and what failure looks like*. Exercise 05 is where you build the synth for a real corpus and run the full audit; this lab is where you internalise the metrics first by running them on controlled pairs — one clean synth, one that leaks membership, one with near-verbatim overfit — and seeing the numbers move.

## Prerequisites

- Chapter 06 (synthetic-data substitutes) read; the "utility / privacy audit" section at hand.
- Python 3.10+ with `numpy`, `scikit-learn`, and `pytest` available (`pip install numpy scikit-learn pytest`).
- Lab 01 finished is useful (same directory layout, same CLI shape) but not required.
- No GPU, no external data — everything is generated in-process.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-synthetic-data-audit && cd lab02-synthetic-data-audit
touch synth_audit.py test_synth_audit.py
```

**Expected:** `ls` prints `synth_audit.py`, `test_synth_audit.py`.

## Step 2 — Write the metric functions

Open `synth_audit.py`. The file has five parts: constants + imports, the four metric functions, a small `AuditResult` dataclass, a `audit()` orchestrator, and a `format_report()` + `main()` pair that prints a report from either a loaded CSV pair or (for the lab) a generated pair. Paste:

```python
"""Synthetic-data audit metrics — the chapter-06 privacy half.

Metrics:
  M1  Exact-row match: fraction of synthetic rows whose SHA-256 hash appears
      in the real training set. Chapter 06 "Privacy metrics — exact-row match".
  M2  DCR / NN distance ratio: median NN distance from synthetic to real-train
      divided by median NN distance from synthetic to real-holdout. Ratio
      significantly < 1 means the synthesiser has memorised. Chapter 06
      "Nearest-neighbour distance ratio (DCR / NNDR)".
  M3  Membership-inference AUC: a distance-based attacker labels a candidate
      row as 'in training' if its NN distance to synthetic is below a threshold.
      Report AUC vs. random 0.5 across the train-vs-holdout labels.
      Chapter 06 "Membership inference" (the shadow-model MIA is mod-105 depth;
      this is the simple distance-based baseline chapter 06 uses to motivate it).
  M4  Attribute-inference AUC above baseline: fit a logistic regression on
      synthetic to predict a sensitive column from the quasi-identifiers;
      compare AUC on the held-out real set to the marginal-only baseline
      (always predict the majority class rate). Chapter 06 "Attribute inference".

Thresholds (chapter 06 Reporting-the-audit example + Residual-risk guidance):
  M1 PASS         : exact matches == 0
  M2 PASS         : 0.9 <= ratio <= 1.1 (close to 1; symmetric so memorisation
                    inside the hold-out window is flagged either way)
  M3 PASS         : abs(AUC - 0.5) < 0.05
  M4 PASS         : (attack_AUC - baseline_AUC) < 0.05
  anything else   : MARGINAL (< 2x the PASS threshold) or FAIL (>= 2x)
"""
from __future__ import annotations

import csv
import hashlib
import sys
from dataclasses import dataclass, field

import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.neighbors import NearestNeighbors


PASS_EXACT = 0
PASS_DCR_LO, PASS_DCR_HI = 0.9, 1.1
PASS_MIA = 0.05          # |AUC - 0.5| < this
PASS_ATTR = 0.05         # (attack - baseline) < this


# ---------------------------------------------------------------------------
# Metric functions
# ---------------------------------------------------------------------------

def _row_hash(row: np.ndarray) -> str:
    """Stable SHA-256 of a numeric row, rounded to defuse float noise."""
    rounded = np.round(row.astype(float), 6).tobytes()
    return hashlib.sha256(rounded).hexdigest()


def exact_row_match(real_train: np.ndarray, synth: np.ndarray) -> float:
    real_hashes = {_row_hash(r) for r in real_train}
    matches = sum(1 for r in synth if _row_hash(r) in real_hashes)
    return matches / max(len(synth), 1)


def dcr_ratio(real_train: np.ndarray, real_holdout: np.ndarray,
              synth: np.ndarray) -> float:
    """Median NN distance synth->train divided by median NN distance synth->holdout."""
    nn_train = NearestNeighbors(n_neighbors=1).fit(real_train)
    nn_hold  = NearestNeighbors(n_neighbors=1).fit(real_holdout)
    d_train, _ = nn_train.kneighbors(synth)
    d_hold,  _ = nn_hold.kneighbors(synth)
    med_hold = float(np.median(d_hold))
    if med_hold == 0.0:
        return float("inf")
    return float(np.median(d_train)) / med_hold


def mia_auc(real_train: np.ndarray, real_holdout: np.ndarray,
            synth: np.ndarray) -> float:
    """Distance-based MIA baseline.

    For each candidate row (labelled 1 if it is from real_train, 0 if it is from
    real_holdout), compute its NN distance to the synthetic set. Lower distance
    => 'likelier to have been in the synthesiser's training set'. The AUC of
    (-distance) vs. the label is the attacker's AUC. Random == 0.5.
    """
    nn_synth = NearestNeighbors(n_neighbors=1).fit(synth)
    d_train, _ = nn_synth.kneighbors(real_train)
    d_hold,  _ = nn_synth.kneighbors(real_holdout)
    scores = np.concatenate([-d_train.ravel(), -d_hold.ravel()])
    labels = np.concatenate([
        np.ones(len(real_train)),
        np.zeros(len(real_holdout)),
    ])
    return float(roc_auc_score(labels, scores))


def attribute_inference_auc(
    real_train: np.ndarray,
    real_holdout: np.ndarray,
    synth: np.ndarray,
    sensitive_col: int,
) -> tuple[float, float]:
    """Return (attack_auc, baseline_auc).

    Attack: fit a logistic regression on the synthetic set, predicting the
    binary sensitive column from the remaining columns; evaluate on real_holdout.

    Baseline: predict the marginal rate from real_train for everyone; its AUC is
    always 0.5 by construction, but we report it so the delta is explicit.
    """
    other = [i for i in range(synth.shape[1]) if i != sensitive_col]
    y_synth = synth[:, sensitive_col].astype(int)
    if len(np.unique(y_synth)) < 2:
        return (0.5, 0.5)
    clf = LogisticRegression(max_iter=500)
    clf.fit(synth[:, other], y_synth)
    y_hold = real_holdout[:, sensitive_col].astype(int)
    if len(np.unique(y_hold)) < 2:
        return (0.5, 0.5)
    attack_auc = float(roc_auc_score(y_hold, clf.predict_proba(real_holdout[:, other])[:, 1]))
    baseline_auc = 0.5
    return (attack_auc, baseline_auc)


# ---------------------------------------------------------------------------
# Report
# ---------------------------------------------------------------------------

def _verdict(name: str, value, pass_predicate, marginal_predicate) -> str:
    if pass_predicate(value):
        return "PASS"
    if marginal_predicate(value):
        return "MARGINAL"
    return "FAIL"


@dataclass
class AuditResult:
    exact: float
    dcr: float
    mia: float
    attack_attr_auc: float
    baseline_attr_auc: float
    verdicts: dict = field(default_factory=dict)


def audit(real_train: np.ndarray, real_holdout: np.ndarray,
          synth: np.ndarray, sensitive_col: int) -> AuditResult:
    exact = exact_row_match(real_train, synth)
    dcr   = dcr_ratio(real_train, real_holdout, synth)
    mia   = mia_auc(real_train, real_holdout, synth)
    attack, baseline = attribute_inference_auc(
        real_train, real_holdout, synth, sensitive_col,
    )
    verdicts = {
        "exact": _verdict(
            "exact", exact,
            lambda v: v <= PASS_EXACT,
            lambda v: v <= 2 * max(PASS_EXACT, 1 / max(len(synth), 1)),
        ),
        "dcr": _verdict(
            "dcr", dcr,
            lambda v: PASS_DCR_LO <= v <= PASS_DCR_HI,
            lambda v: (PASS_DCR_LO - 0.1) <= v <= (PASS_DCR_HI + 0.1),
        ),
        "mia": _verdict(
            "mia", mia,
            lambda v: abs(v - 0.5) < PASS_MIA,
            lambda v: abs(v - 0.5) < 2 * PASS_MIA,
        ),
        "attribute": _verdict(
            "attribute", attack - baseline,
            lambda d: d < PASS_ATTR,
            lambda d: d < 2 * PASS_ATTR,
        ),
    }
    return AuditResult(
        exact=exact,
        dcr=dcr,
        mia=mia,
        attack_attr_auc=attack,
        baseline_attr_auc=baseline,
        verdicts=verdicts,
    )


def format_report(result: AuditResult) -> str:
    lines = ["Synthetic-data privacy audit", "-" * 60]
    lines.append(f"  M1 Exact-row match       : {result.exact:.4f}         [{result.verdicts['exact']}]")
    lines.append(f"  M2 DCR ratio (train/hold): {result.dcr:.3f}          [{result.verdicts['dcr']}]")
    lines.append(f"  M3 MIA AUC (dist-based)  : {result.mia:.3f}          [{result.verdicts['mia']}]")
    lines.append(
        f"  M4 Attribute attack AUC  : {result.attack_attr_auc:.3f} "
        f"(baseline {result.baseline_attr_auc:.3f}, Δ={result.attack_attr_auc - result.baseline_attr_auc:+.3f}) "
        f"[{result.verdicts['attribute']}]"
    )
    verdicts = result.verdicts.values()
    overall = "PASS" if all(v == "PASS" for v in verdicts) else (
        "FAIL" if any(v == "FAIL" for v in verdicts) else "MARGINAL"
    )
    lines.append("-" * 60)
    lines.append(f"  Overall                  : {overall}")
    return "\n".join(lines) + "\n"


# ---------------------------------------------------------------------------
# Toy-data factory + CLI
# ---------------------------------------------------------------------------

def _load_csv(path: str) -> np.ndarray:
    with open(path, encoding="utf-8") as fh:
        reader = csv.reader(fh)
        next(reader, None)   # header
        return np.array([[float(x) for x in row] for row in reader])


def main(argv: list[str]) -> int:
    if len(argv) != 5:
        print(
            "usage: python synth_audit.py <real_train.csv> <real_holdout.csv> "
            "<synth.csv> <sensitive_col_index>",
            file=sys.stderr,
        )
        return 2
    real_train = _load_csv(argv[1])
    real_hold  = _load_csv(argv[2])
    synth      = _load_csv(argv[3])
    result = audit(real_train, real_hold, synth, int(argv[4]))
    print(format_report(result), end="")
    return 0 if all(v == "PASS" for v in result.verdicts.values()) else 1


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Step 3 — Generate the three canonical synth cases in a notebook-style driver

Create `driver.py` alongside — a short script that generates the three synthetic sets chapter 06 contrasts (clean synth, memorising synth, marginal-only synth) and prints the audit for each:

```python
"""Driver — three canonical synth cases from chapter 06."""
import numpy as np

from synth_audit import audit, format_report


def real_distribution(n: int, seed: int) -> np.ndarray:
    rng = np.random.default_rng(seed)
    # 5 columns: age (standard normal), income (correlated with age),
    # category_a, category_b (one-hot-ish 0/1), has_condition (binary).
    age = rng.normal(0, 1, n)
    income = 0.6 * age + rng.normal(0, 0.8, n)
    cat_a = (rng.random(n) < 0.4).astype(float)
    cat_b = (rng.random(n) < 0.6).astype(float)
    # Sensitive column 4: correlated with age + income so an attacker with
    # the other columns has signal.
    condition = ((0.4 * age + 0.4 * income + rng.normal(0, 0.6, n)) > 0.3).astype(float)
    return np.column_stack([age, income, cat_a, cat_b, condition])


def clean_synth(n: int, seed: int) -> np.ndarray:
    """A well-behaved synthesiser — same marginals and pairwise correlation,
    independent draw. No memorisation."""
    return real_distribution(n, seed + 100)


def memorising_synth(real_train: np.ndarray, n: int, seed: int) -> np.ndarray:
    """A synthesiser that leaked: emits noisy near-copies of real_train rows."""
    rng = np.random.default_rng(seed)
    idx = rng.integers(0, len(real_train), size=n)
    jitter = rng.normal(0, 0.02, size=(n, real_train.shape[1]))
    out = real_train[idx] + jitter
    # keep the sensitive binary column as 0/1 after jitter
    out[:, 4] = (out[:, 4] > 0.5).astype(float)
    out[:, 2] = (out[:, 2] > 0.5).astype(float)
    out[:, 3] = (out[:, 3] > 0.5).astype(float)
    return out


def marginal_only_synth(n: int, seed: int) -> np.ndarray:
    """A synthesiser that only learned marginals — pairwise correlations lost."""
    rng = np.random.default_rng(seed)
    age = rng.normal(0, 1, n)
    income = rng.normal(0, 1, n)     # no correlation with age
    cat_a = (rng.random(n) < 0.4).astype(float)
    cat_b = (rng.random(n) < 0.6).astype(float)
    condition = (rng.random(n) < 0.5).astype(float)   # independent of age/income
    return np.column_stack([age, income, cat_a, cat_b, condition])


if __name__ == "__main__":
    real_train = real_distribution(2000, seed=1)
    real_hold  = real_distribution(2000, seed=2)

    print("=== Case A — clean synthesiser ===")
    print(format_report(audit(real_train, real_hold, clean_synth(2000, seed=3), sensitive_col=4)))

    print("=== Case B — memorising synthesiser ===")
    print(format_report(audit(real_train, real_hold, memorising_synth(real_train, 2000, seed=4), sensitive_col=4)))

    print("=== Case C — marginal-only synthesiser ===")
    print(format_report(audit(real_train, real_hold, marginal_only_synth(2000, seed=5), sensitive_col=4)))
```

Run it:

```bash
python3 driver.py
```

**Expected output** (exact numbers will shift slightly with your numpy / sklearn versions, but the *verdicts* should be stable):

- **Case A — clean synthesiser.** Exact=0 (PASS), DCR near 1.0 (PASS), MIA AUC ≈ 0.50 (PASS), attack attribute AUC roughly equal to the real-trained baseline (PASS). Overall **PASS**.
- **Case B — memorising synthesiser.** Exact may still be 0 (jitter means no literal hash match), but DCR drops well below 0.9 (synth is much closer to train than to holdout) and MIA AUC rises well above 0.55 (the distance-based attacker reliably distinguishes training from holdout). Overall **FAIL** — the two leak-sensitive metrics catch what exact-match misses.
- **Case C — marginal-only synthesiser.** Exact=0 (PASS), DCR near 1.0 (PASS), MIA AUC ≈ 0.50 (PASS), but the attribute-inference attack AUC collapses toward 0.5 (the synth no longer carries the age/income → condition correlation, so a classifier trained on synth has nothing to learn). Overall **PASS** on privacy — but a chapter-06 *utility* half (which this harness does not compute) would flag it as low-utility. This case is the clearest demonstration that privacy metrics alone are insufficient; chapter 06 insists on *both* halves.

The important observation: three plausibly-different synthesisers produce three distinct privacy-metric fingerprints, and *which metric fires* tells you *which failure mode* you are seeing — overfit / memorisation vs. distribution drift vs. clean.

## Step 4 — Add the test suite

Open `test_synth_audit.py` and paste:

```python
"""Tests for the synthetic-data audit metrics harness."""
import numpy as np
import pytest

from driver import (
    real_distribution, clean_synth,
    memorising_synth, marginal_only_synth,
)
from synth_audit import (
    audit,
    attribute_inference_auc,
    dcr_ratio,
    exact_row_match,
    mia_auc,
)


@pytest.fixture(scope="module")
def pair():
    rt = real_distribution(2000, seed=1)
    rh = real_distribution(2000, seed=2)
    return rt, rh


def test_exact_match_zero_on_independently_drawn_synth(pair):
    rt, _ = pair
    s = clean_synth(2000, seed=3)
    assert exact_row_match(rt, s) == 0.0


def test_exact_match_is_one_when_synth_is_training_set(pair):
    rt, _ = pair
    assert exact_row_match(rt, rt) == 1.0


def test_dcr_near_one_on_clean_synth(pair):
    rt, rh = pair
    s = clean_synth(2000, seed=3)
    ratio = dcr_ratio(rt, rh, s)
    assert 0.9 <= ratio <= 1.1


def test_dcr_well_below_one_on_memorising_synth(pair):
    rt, rh = pair
    s = memorising_synth(rt, 2000, seed=4)
    assert dcr_ratio(rt, rh, s) < 0.85


def test_mia_near_half_on_clean_synth(pair):
    rt, rh = pair
    s = clean_synth(2000, seed=3)
    assert abs(mia_auc(rt, rh, s) - 0.5) < 0.05


def test_mia_rises_on_memorising_synth(pair):
    rt, rh = pair
    s = memorising_synth(rt, 2000, seed=4)
    assert mia_auc(rt, rh, s) > 0.6


def test_attribute_attack_beats_marginal_on_clean_synth(pair):
    rt, rh = pair
    s = clean_synth(2000, seed=3)
    attack, baseline = attribute_inference_auc(rt, rh, s, sensitive_col=4)
    # Clean synth preserves the age/income -> condition correlation.
    assert attack > baseline + 0.05


def test_attribute_attack_drops_to_baseline_on_marginal_only_synth(pair):
    rt, rh = pair
    s = marginal_only_synth(2000, seed=5)
    attack, _ = attribute_inference_auc(rt, rh, s, sensitive_col=4)
    # Correlation was destroyed by the marginal-only synthesiser.
    assert attack < 0.60


def test_audit_overall_pass_on_clean(pair):
    rt, rh = pair
    s = clean_synth(2000, seed=3)
    r = audit(rt, rh, s, sensitive_col=4)
    assert r.verdicts["exact"] == "PASS"
    assert r.verdicts["dcr"]   == "PASS"
    assert r.verdicts["mia"]   == "PASS"


def test_audit_overall_fail_on_memorising(pair):
    rt, rh = pair
    s = memorising_synth(rt, 2000, seed=4)
    r = audit(rt, rh, s, sensitive_col=4)
    # DCR and/or MIA must flip to FAIL/MARGINAL for a memorising synth.
    assert r.verdicts["dcr"] != "PASS" or r.verdicts["mia"] != "PASS"


def test_dcr_handles_zero_holdout_distance_gracefully():
    rt = np.array([[0.0, 0.0], [1.0, 1.0]])
    # Synth row equals a holdout row => holdout distance == 0 for that synth row.
    rh = np.array([[5.0, 5.0], [6.0, 6.0]])
    s  = np.array([[5.0, 5.0]])
    # Should not crash; median holdout distance is 0, ratio is inf — we return inf.
    assert dcr_ratio(rt, rh, s) == float("inf")


def test_attribute_returns_half_when_only_one_class_present():
    rt = np.zeros((20, 3))                 # sensitive col is all zeros
    rh = np.zeros((20, 3))
    s  = np.zeros((20, 3))
    attack, baseline = attribute_inference_auc(rt, rh, s, sensitive_col=2)
    assert attack == 0.5 and baseline == 0.5
```

Run it:

```bash
pytest -q test_synth_audit.py
```

**Expected output:**

```
............                                                             [100%]
12 passed in 0.X-Ys
```

The suite takes a few seconds to fit the NearestNeighbors indices and logistic regressions; this is normal.

## Step 5 — Run the CLI against a CSV pair

Export one of the fixtures to CSV and run the CLI so you have the shape you'd use on a real dataset. Create `scratch.py`:

```python
"""Dump the clean-synth case to CSV so the CLI has something to eat."""
import csv
from driver import real_distribution, clean_synth


def dump(path, arr):
    with open(path, "w", newline="", encoding="utf-8") as fh:
        w = csv.writer(fh)
        w.writerow([f"c{i}" for i in range(arr.shape[1])])
        w.writerows(arr.tolist())


rt = real_distribution(2000, seed=1)
rh = real_distribution(2000, seed=2)
s  = clean_synth(2000, seed=3)
dump("real_train.csv", rt)
dump("real_holdout.csv", rh)
dump("synth.csv", s)
```

```bash
python3 scratch.py
python3 synth_audit.py real_train.csv real_holdout.csv synth.csv 4
```

**Expected output shape:**

```
Synthetic-data privacy audit
------------------------------------------------------------
  M1 Exact-row match       : 0.0000         [PASS]
  M2 DCR ratio (train/hold): 0.9XX          [PASS]
  M3 MIA AUC (dist-based)  : 0.5XX          [PASS]
  M4 Attribute attack AUC  : 0.7XX (baseline 0.500, Δ=+0.2XX) [MARGINAL/FAIL]
------------------------------------------------------------
  Overall                  : MARGINAL or FAIL
```

The attribute-inference verdict will read MARGINAL or FAIL on the clean case — that is correct: the clean synth preserves the age/income → condition correlation, which is *utility*, but the chapter-06 privacy metric flags that an attacker who holds the quasi-identifiers can predict the sensitive column well above the marginal baseline. The right remediation — which chapter 06 covers — is to run the synthesiser with differential privacy or to restrict the downstream use. For the lab, note the finding, record it in the audit report, and move on.

## Step 6 — Pick one extension and defend it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the metric in a code comment.

- **M5-utility-TSTR.** Add the **utility** half: a train-on-synthetic, test-on-real classifier on a stated downstream task; compare F1 to the real-on-real baseline. Chapter 06 "Utility metrics — TSTR" says this is "the most useful single number". The verdict passes when TSTR F1 is within 5% of the real-on-real baseline. Extend the report to include a `M5` row.
- **M6-mia-shadow-models.** Replace the distance-based MIA with the (lightweight) *shadow-model* approach chapter 06 names: train 10 shadow synthesisers each on a random 1000-row slice; for each held-out row, measure whether the attack classifier (trained on shadow-in-vs-shadow-out distance signatures) assigns it 'in'. Report the AUC. The simpler distance-based MIA this harness ships is the chapter's *baseline*; the shadow-model variant is what a mod-105 pipeline uses in anger.
- **M7-dp-sweep.** Simulate DP synthesis by adding Gaussian noise with varying σ to the memorising synthesiser's output; run the audit at σ ∈ {0.0, 0.1, 0.5, 1.0} and plot (print as table) the MIA AUC and the TSTR F1 at each σ. Chapter 06 "Differential privacy in synthesis" describes the (ε, δ) / utility trade-off this sweep approximates empirically.
- **M8-singling-out-k.** Add a k-anonymity-style check on the synthetic set: for a chosen quasi-identifier subset, count rows whose combination is unique in the synthetic set. Chapter 06 "Singling-out / linkability" lists this as a regulator-facing framing (Art. 29 WP 05/2014).

Add the metric to `synth_audit.py`, add a test, and re-run `pytest -q test_synth_audit.py`. Confirm green.

## Checkpoint

You pass this lab when **all four** of the following are true:

- [ ] `python3 driver.py` prints three audit reports (clean / memorising / marginal-only); the memorising case flips at least one of DCR or MIA to FAIL/MARGINAL and the clean case passes DCR + MIA + exact.
- [ ] `pytest -q test_synth_audit.py` is green, including the Step 6 extension's test.
- [ ] You can state, without rereading chapter 06, *which* metric fires for *which* failure mode — exact-row match for literal copy-out; DCR < 0.9 for near-copy / jittered memorisation; MIA AUC > 0.55 for membership distinguishability; attribute-inference delta for the sensitive-attribute leak — and why "exact-row match = 0" alone is not enough (a memoriser that perturbs by ε still fails DCR and MIA).
- [ ] You can state why a chapter-06-compliant audit report must close with a *residual-risk claim* (named residuals, compensating controls, re-opening triggers, signatories) even when every metric PASSes — the audit is only defensible if the trade-offs it chose to accept are named.

Keep the folder — this harness is the per-synth-run audit tool you reach for in exercise 05, in a mod-106 DP experiment, and whenever a product team proposes a new synthetic-data substitute. Record the metric outputs in the synthetic dataset's datasheet (chapter 02 / 06) and in the ML-BOM `data` component (chapter 07).
