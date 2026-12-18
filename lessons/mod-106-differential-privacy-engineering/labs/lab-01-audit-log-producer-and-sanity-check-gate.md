# Lab 01 — DP-SGD Audit-Log Producer, Cross-Accountant Check, and Sanity-Check CI Gate

**Duration:** ~75 minutes · **Primary chapters:** 02 + 09 (secondary: 03) · **Output:** a runnable Python CLI + a committed pytest suite + a chapter-09 shaped `audit-log.json` for a fixed mechanism spec

## Objective

Chapter 02 defines the audit-log schema; chapter 03 says `engine.accountant.get_epsilon` is called per-epoch and persisted; chapter 09 names `audit-log.json` as one of the six release-package files that a technical auditor replays to reconstruct the ε claim. This lab builds the artifact those chapters assume on the output side — the CLI that consumes a mechanism specification `(q, σ, T, δ, library_version, run_id, git_sha)` and emits the chapter-09-shaped `audit-log.json` with:

- A **per-epoch ε trace** at a fixed δ (chapter 02's "compute ε at every epoch, not just at the end" discipline).
- A **primary accountant** (Opacus `PRVAccountant`) ε + a **cross-check accountant** (Microsoft `prv_accountant`) ε (chapter 02's "cross-check with an independent accountant" discipline).
- The **five sanity checks** from chapter 02's "sanity checks every accountant should pass" section — monotonicity in `T`, monotonicity in `σ`, monotonicity in `q`, cross-library agreement to within 10 %, and the degenerate-case trio (σ → ∞, σ → 0, q = 0).
- A **merge-blocker exit code** if any sanity check fails — the CI-gate pattern chapter 09 names for the release-package linter workflow.

This lab is **not** a replacement for exercise 01 (which does the cross-σ / cross-T sweep and writes the comparison `results.md`). Exercise 01 is the **analysis** that justifies which accountant you quote; this lab is the **CI-shaped audit artifact** that persists one chosen mechanism specification's ε, cross-check, and sanity-check verdict in the chapter-09 release-package schema. Exercise 01 produces a CSV + plots; this lab produces one `audit-log.json` per run plus a pytest suite that pins the schema. The two run back to back in a release pipeline.

Nothing here trains a model. Every ε is computed from `(q, σ, T, δ)` alone by invoking accountant classes directly — the mechanism is specified, not executed.

## Prerequisites

- Chapter 01 (DP foundations — accountant family vocabulary) and chapter 02 (library mapping, audit-log schema, sensitivity-assumption trap, sanity checks) read.
- Chapter 09 (release-package schema and NIST SP 800-226 mapping) read — the `audit-log.json` shape this lab emits lives in `release-{id}/audit-log.json`.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `opacus`, `prv-accountant`, and `pytest`:

  ```bash
  pip install 'opacus>=1.5.0' 'prv-accountant>=0.2.0' pytest
  ```

  Opacus brings in a sizable PyTorch dependency; that is expected. No GPU is needed — we only touch accountant classes.
- A scratch folder you can commit into or throw away — this lab writes about ~300 lines of Python plus a handful of JSON fixtures.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-audit-log/{artefacts,fixtures} && cd lab01-audit-log
touch audit_log.py test_audit_log.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `audit_log.py`, `test_audit_log.py`.

## Step 2 — Author the audit-log producer CLI

Open `audit_log.py`. The file has five sections: the mechanism-spec dataclass, the primary/cross-check accountants, the five sanity checks, the audit-log emitter, and the CLI. Paste:

```python
"""DP-SGD audit-log producer — chapter 02 + 09 output shape.

Consumes a mechanism specification (q, sigma, T, delta, library_version,
run_id, git_sha, data_sha256) and emits:

  artefacts/<run-id>/
    audit-log.json          (chapter-09 release-package shape)
    sanity-checks.json      (pass/fail per the five chapter-02 checks)

Chapter 02 is explicit that the audit log must carry per-epoch epsilon,
cross-check against an independent accountant, and pin library versions.
Chapter 09 names audit-log.json as one of the six release-package files.
The caller (CI / release pipeline) passes git_sha + data_sha256 + run
timestamp so the harness is deterministic and the output is byte-stable
for reproducibility tests.

This file does not train a model; it exercises accountant classes
only. The sensitivity assumption the accountant premises on (chapter
02: BN removed, Poisson sampling, per-sample clipping) is the caller's
attestation and lives in engineering-attestations.md, not here.
"""
from __future__ import annotations

import argparse
import json
import math
import sys
from dataclasses import asdict, dataclass, field
from pathlib import Path

import opacus
from opacus.accountants import PRVAccountant, RDPAccountant
from prv_accountant import PRVAccountant as MsftPRVAccountant
import prv_accountant


# --- Spec and output dataclasses -------------------------------------------


@dataclass(frozen=True)
class MechanismSpec:
    """The (q, sigma, T, delta) + composition unit the accountant acts on.

    Chapter 02: the three pieces that must agree are the mechanism spec,
    the accountant, and the target delta. This dataclass is the first.
    """
    sampling_rate: float          # q — Poisson sampling rate
    noise_multiplier: float       # sigma — noise scale / clipping norm
    clipping_norm: float          # C — the sensitivity premise; not in eps directly
    steps_per_epoch: int
    n_epochs: int
    target_delta: float
    neighbouring_relation: str    # "add_or_remove_one_record" | "replace_one_record"
    granularity: str              # "record_level" | "user_level" | "event_level"


@dataclass
class EpochTrace:
    epoch: int
    cum_steps: int
    epsilon_at_delta: float


@dataclass
class AccountantRecord:
    name: str
    library: str
    version: str
    tightness_note: str
    final_epsilon_at_delta: float


# --- Accountants -----------------------------------------------------------


def opacus_prv_trace(spec: MechanismSpec) -> list[EpochTrace]:
    """Opacus PRVAccountant — the primary accountant (opacus>=1.5 default).

    Chapter 03: engine.accountant.get_epsilon(delta=...) is called at each
    epoch and persisted. Here we do the equivalent directly — step the
    accountant once per training step, read epsilon after every epoch.
    """
    acct = PRVAccountant()
    trace: list[EpochTrace] = []
    cum_steps = 0
    for epoch in range(1, spec.n_epochs + 1):
        for _ in range(spec.steps_per_epoch):
            acct.step(noise_multiplier=spec.noise_multiplier,
                      sample_rate=spec.sampling_rate)
            cum_steps += 1
        eps = float(acct.get_epsilon(delta=spec.target_delta))
        trace.append(EpochTrace(epoch, cum_steps, eps))
    return trace


def opacus_rdp_eps(spec: MechanismSpec) -> float:
    """Opacus RDPAccountant — the historic default; slightly looser on SGM.

    Chapter 02: RDP is the sanity-check cross-row, not the primary row,
    on modern Opacus.
    """
    acct = RDPAccountant()
    for _ in range(spec.n_epochs * spec.steps_per_epoch):
        acct.step(noise_multiplier=spec.noise_multiplier,
                  sample_rate=spec.sampling_rate)
    return float(acct.get_epsilon(delta=spec.target_delta))


def msft_prv_eps(spec: MechanismSpec) -> float:
    """Microsoft prv_accountant — the independent cross-check.

    Chapter 02: 'Compare the epsilon from your production accountant to
    prv_accountant (Microsoft) and dp_accounting (Google) on the same
    (q, sigma, T, delta). Agreement to within 5 % is normal; disagreement
    > 10 % is a bug or an assumption mismatch.'
    """
    T = spec.n_epochs * spec.steps_per_epoch
    acct = MsftPRVAccountant(
        noise_multiplier=spec.noise_multiplier,
        sampling_probability=spec.sampling_rate,
        delta=spec.target_delta,
        eps_error=0.1,
        max_compositions=T,
    )
    _, eps_hi, _ = acct.compute_epsilon(num_compositions=T)
    return float(eps_hi)


# --- Sanity checks ---------------------------------------------------------


@dataclass
class SanityResult:
    name: str
    passed: bool
    detail: str


def check_monotonic_in_T(spec: MechanismSpec) -> SanityResult:
    """Chapter 02: 'For fixed q, sigma, delta, epsilon is monotonically
    non-decreasing in T.' Buggy RDP implementations have failed this.
    """
    T_values = [max(1, spec.steps_per_epoch), spec.steps_per_epoch * spec.n_epochs]
    eps_values: list[float] = []
    for T in T_values:
        acct = PRVAccountant()
        for _ in range(T):
            acct.step(noise_multiplier=spec.noise_multiplier,
                      sample_rate=spec.sampling_rate)
        eps_values.append(float(acct.get_epsilon(delta=spec.target_delta)))
    ok = eps_values[0] <= eps_values[1] + 1e-9
    return SanityResult(
        name="monotonicity_in_T",
        passed=ok,
        detail=f"eps(T={T_values[0]})={eps_values[0]:.4f} <= "
               f"eps(T={T_values[1]})={eps_values[1]:.4f}: {ok}",
    )


def check_monotonic_in_sigma(spec: MechanismSpec) -> SanityResult:
    """Chapter 02: 'For fixed q, T, delta, epsilon is monotonically
    non-increasing in sigma.'
    """
    T = spec.n_epochs * spec.steps_per_epoch
    sigma_values = [spec.noise_multiplier, spec.noise_multiplier * 1.5]
    eps_values: list[float] = []
    for sigma in sigma_values:
        acct = PRVAccountant()
        for _ in range(T):
            acct.step(noise_multiplier=sigma, sample_rate=spec.sampling_rate)
        eps_values.append(float(acct.get_epsilon(delta=spec.target_delta)))
    ok = eps_values[0] >= eps_values[1] - 1e-9
    return SanityResult(
        name="monotonicity_in_sigma",
        passed=ok,
        detail=f"eps(sigma={sigma_values[0]})={eps_values[0]:.4f} >= "
               f"eps(sigma={sigma_values[1]})={eps_values[1]:.4f}: {ok}",
    )


def check_monotonic_in_q(spec: MechanismSpec) -> SanityResult:
    """Chapter 02: 'For fixed sigma, T, delta, epsilon is monotonically
    non-decreasing in q (except at extremely small q where the floor is
    dominated by delta-side effects).'
    """
    T = spec.n_epochs * spec.steps_per_epoch
    q_values = [spec.sampling_rate, min(1.0, spec.sampling_rate * 2.0)]
    eps_values: list[float] = []
    for q in q_values:
        acct = PRVAccountant()
        for _ in range(T):
            acct.step(noise_multiplier=spec.noise_multiplier, sample_rate=q)
        eps_values.append(float(acct.get_epsilon(delta=spec.target_delta)))
    ok = eps_values[0] <= eps_values[1] + 1e-9
    return SanityResult(
        name="monotonicity_in_q",
        passed=ok,
        detail=f"eps(q={q_values[0]:.3e})={eps_values[0]:.4f} <= "
               f"eps(q={q_values[1]:.3e})={eps_values[1]:.4f}: {ok}",
    )


def check_cross_library_agreement(
    opacus_eps: float, msft_eps: float, tolerance_frac: float = 0.10,
) -> SanityResult:
    """Chapter 02: 'Agreement to within 5 % is normal; disagreement > 10 %
    is a bug or an assumption mismatch.' We flag disagreement > 10 %.
    """
    if opacus_eps == 0 and msft_eps == 0:
        rel = 0.0
    else:
        rel = abs(opacus_eps - msft_eps) / max(opacus_eps, msft_eps, 1e-12)
    ok = rel <= tolerance_frac
    return SanityResult(
        name="cross_library_agreement_within_10pct",
        passed=ok,
        detail=f"opacus_prv={opacus_eps:.4f}, msft_prv={msft_eps:.4f}, "
               f"rel_diff={rel:.3%}: {ok}",
    )


def check_degenerate_cases(spec: MechanismSpec) -> SanityResult:
    """Chapter 02: 'sigma = infinity should give epsilon -> 0; sigma = 0
    should give epsilon -> infinity; q = 0 should give epsilon = 0.'

    PRVAccountant's numerical grid may not accept sigma = infinity
    directly; we test sigma very large as a proxy, and q = 0 as the no-
    sampling case.
    """
    # Large sigma — expect very small epsilon.
    acct_large = PRVAccountant()
    acct_large.step(noise_multiplier=1e6, sample_rate=spec.sampling_rate)
    eps_large_sigma = float(acct_large.get_epsilon(delta=spec.target_delta))

    # q = 0 — no example ever sampled; expect epsilon = 0.
    acct_zero_q = PRVAccountant()
    acct_zero_q.step(noise_multiplier=spec.noise_multiplier, sample_rate=0.0)
    eps_zero_q = float(acct_zero_q.get_epsilon(delta=spec.target_delta))

    ok = (eps_large_sigma < 0.01) and (eps_zero_q < 1e-6)
    return SanityResult(
        name="degenerate_cases",
        passed=ok,
        detail=f"eps(sigma=1e6)={eps_large_sigma:.4e} (expect ~0); "
               f"eps(q=0)={eps_zero_q:.4e} (expect 0): {ok}",
    )


# --- Audit-log emitter -----------------------------------------------------


def write_audit_log(
    out_dir: Path, run_id: str, spec: MechanismSpec,
    trace: list[EpochTrace],
    primary: AccountantRecord, cross_check: AccountantRecord,
    sanity: list[SanityResult],
    git_sha: str, data_sha256: str, run_timestamp: str,
) -> dict:
    """Chapter 09 release-package schema for audit-log.json."""
    data = {
        "run_id": run_id,
        "git_sha_of_training_code": git_sha,
        "data_sha256": data_sha256,
        "run_timestamp": run_timestamp,
        "mechanism": "sampled_gaussian",
        "accountant": asdict(primary),
        "cross_check_accountant": asdict(cross_check),
        "mechanism_params": {
            "sampling_rate": spec.sampling_rate,
            "noise_multiplier": spec.noise_multiplier,
            "clipping_norm_C": spec.clipping_norm,
            "steps_per_epoch": spec.steps_per_epoch,
            "n_epochs": spec.n_epochs,
            "sampling_regime": "poisson_true",  # attestation — caller enforces
        },
        "neighbouring_relation": spec.neighbouring_relation,
        "granularity": spec.granularity,
        "epochs": [asdict(t) for t in trace],
        "final_claim": {
            "epsilon": primary.final_epsilon_at_delta,
            "delta": spec.target_delta,
        },
        "sanity_checks": {s.name: ("pass" if s.passed else "fail") for s in sanity},
        "sanity_check_details": {s.name: s.detail for s in sanity},
    }
    (out_dir / "audit-log.json").write_text(
        json.dumps(data, indent=2, sort_keys=True) + "\n", encoding="utf-8",
    )
    (out_dir / "sanity-checks.json").write_text(
        json.dumps(
            [{"name": s.name, "passed": s.passed, "detail": s.detail} for s in sanity],
            indent=2, sort_keys=True,
        ) + "\n",
        encoding="utf-8",
    )
    return data


# --- CLI -------------------------------------------------------------------


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--run-id", required=True,
                    help="Release identifier; becomes artefacts/<run-id>/.")
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument("--sampling-rate", type=float, required=True, help="q.")
    ap.add_argument("--noise-multiplier", type=float, required=True, help="sigma.")
    ap.add_argument("--clipping-norm", type=float, default=1.0, help="C.")
    ap.add_argument("--steps-per-epoch", type=int, required=True)
    ap.add_argument("--n-epochs", type=int, required=True)
    ap.add_argument("--target-delta", type=float, required=True)
    ap.add_argument("--neighbouring-relation", default="add_or_remove_one_record",
                    choices=["add_or_remove_one_record", "replace_one_record"])
    ap.add_argument("--granularity", default="record_level",
                    choices=["record_level", "user_level", "event_level"])
    ap.add_argument("--git-sha", default="unknown",
                    help="Git SHA of the training code, passed in by CI.")
    ap.add_argument("--data-sha256", default="unknown",
                    help="SHA256 of the input dataset, passed in by CI.")
    ap.add_argument("--run-timestamp", default="unknown",
                    help="ISO timestamp, passed in by CI (deterministic output).")
    args = ap.parse_args(argv)

    spec = MechanismSpec(
        sampling_rate=args.sampling_rate,
        noise_multiplier=args.noise_multiplier,
        clipping_norm=args.clipping_norm,
        steps_per_epoch=args.steps_per_epoch,
        n_epochs=args.n_epochs,
        target_delta=args.target_delta,
        neighbouring_relation=args.neighbouring_relation,
        granularity=args.granularity,
    )

    out = args.out_dir / args.run_id
    out.mkdir(parents=True, exist_ok=True)

    print(f"Spec: q={spec.sampling_rate}, sigma={spec.noise_multiplier}, "
          f"T={spec.n_epochs * spec.steps_per_epoch}, delta={spec.target_delta}")
    trace = opacus_prv_trace(spec)
    opacus_final = trace[-1].epsilon_at_delta
    msft_final = msft_prv_eps(spec)

    primary = AccountantRecord(
        name="PRVAccountant",
        library="opacus",
        version=opacus.__version__,
        tightness_note="Numerical PRV composition; Opacus default as of 1.5.0.",
        final_epsilon_at_delta=opacus_final,
    )
    cross = AccountantRecord(
        name="PRVAccountant",
        library="prv_accountant",
        version=prv_accountant.__version__,
        tightness_note="Independent Microsoft implementation of numerical PRV.",
        final_epsilon_at_delta=msft_final,
    )

    sanity = [
        check_monotonic_in_T(spec),
        check_monotonic_in_sigma(spec),
        check_monotonic_in_q(spec),
        check_cross_library_agreement(opacus_final, msft_final),
        check_degenerate_cases(spec),
    ]

    write_audit_log(
        out, args.run_id, spec, trace, primary, cross, sanity,
        args.git_sha, args.data_sha256, args.run_timestamp,
    )

    # Report.
    print(f"\nRun: {args.run_id}")
    print(f"Artefacts: {out}")
    print(f"Primary  (opacus PRV {opacus.__version__}):     "
          f"epsilon = {opacus_final:.4f} at delta = {spec.target_delta:.1e}")
    print(f"Cross    (prv_accountant {prv_accountant.__version__}):  "
          f"epsilon = {msft_final:.4f} at delta = {spec.target_delta:.1e}")
    print(f"Per-epoch epsilons (every 10 epochs or less):")
    stride = max(1, len(trace) // 10)
    for t in trace[::stride] + ([trace[-1]] if len(trace) > stride else []):
        print(f"  epoch {t.epoch:>4}  cum_steps {t.cum_steps:>7}  "
              f"eps = {t.epsilon_at_delta:.4f}")
    print(f"\nSanity checks:")
    any_failed = False
    for s in sanity:
        marker = "PASS" if s.passed else "FAIL"
        print(f"  [{marker}] {s.name}: {s.detail}")
        if not s.passed:
            any_failed = True

    if any_failed:
        print("\nRESULT: audit log has failing sanity checks; release blocked.")
        return 1
    print("\nRESULT: audit log emitted; all sanity checks pass.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~290 lines. Read it end-to-end before running — every section is named for the chapter line it implements.

## Step 3 — Run against the reference mechanism spec

Chapter 05's model-card template quotes `q = 1.25e-3`, `σ = 1.1`, `T = 40,000` (50 epochs × 800 steps), `δ = 1e-6`, yielding `ε = 4.03` under Opacus PRV cross-checked against `prv_accountant` at `ε = 4.05`. Reproduce that spec directly:

```bash
python3 audit_log.py \
  --run-id reference-mod-106-ch05-example \
  --sampling-rate 0.00125 \
  --noise-multiplier 1.1 \
  --steps-per-epoch 800 \
  --n-epochs 50 \
  --target-delta 1e-6 \
  --git-sha synthetic \
  --data-sha256 synthetic \
  --run-timestamp 2026-12-18T10:00:00Z
```

**Expected shape** (numerical values may drift by a few percent across library versions — chapter 02 says ~5 % is normal):

```
Spec: q=0.00125, sigma=1.1, T=40000, delta=1e-06
Run: reference-mod-106-ch05-example
Artefacts: artefacts/reference-mod-106-ch05-example
Primary  (opacus PRV 1.5.x):     epsilon = 4.0X at delta = 1.0e-06
Cross    (prv_accountant 0.2.x):  epsilon = 4.0X at delta = 1.0e-06
Per-epoch epsilons (every 10 epochs or less):
  epoch    1  cum_steps     800  eps = 0.9X
  ...
  epoch   50  cum_steps   40000  eps = 4.0X

Sanity checks:
  [PASS] monotonicity_in_T: eps(T=800)=0.XX <= eps(T=40000)=4.0X: True
  [PASS] monotonicity_in_sigma: ...
  [PASS] monotonicity_in_q: ...
  [PASS] cross_library_agreement_within_10pct: opacus_prv=4.0X, msft_prv=4.0X, rel_diff=0.X%: True
  [PASS] degenerate_cases: eps(sigma=1e6)=X.XXe-XX (expect ~0); eps(q=0)=0.0000e+00 (expect 0): True

RESULT: audit log emitted; all sanity checks pass.
```

Open `artefacts/reference-mod-106-ch05-example/audit-log.json` — the file should land in the chapter-09 schema with every field from the sketch in chapter 02 + the sanity-check verdict block. Note three things:

- **`final_claim` carries `(epsilon, delta)` as a pair.** Chapter 09's anti-pattern list has "claim.md quotes an ε without a δ" as auto-reject; the same discipline lives in the audit log — the two travel together.
- **`neighbouring_relation` and `granularity` are first-class fields.** Chapter 01: "'ε = 4' with no granularity is a reportable number that is not actually interpretable." The release package's downstream `claim.md` reads these two fields verbatim.
- **`sampling_regime` is an attestation, not a derivation.** The caller passes `poisson_sampling=True` to Opacus; this harness takes it on trust, because it is not actually training. Chapter 09's `engineering-attestations.md` is where the code-reviewer-signed attestation lives.

## Step 4 — Watch the sanity gate fire

Now feed the CLI a mechanism spec that will trigger disagreement between the two accountants. Raise `sigma` by 10× while keeping the rest the same — the two accountants both report tiny ε values, and their absolute difference stays within tolerance, so the check should still pass:

```bash
python3 audit_log.py \
  --run-id sanity-check-large-sigma \
  --sampling-rate 0.00125 --noise-multiplier 11.0 \
  --steps-per-epoch 800 --n-epochs 50 \
  --target-delta 1e-6 \
  --git-sha x --data-sha256 x --run-timestamp x
```

**Expected:** all five sanity checks pass; the final ε is near zero because σ is enormous.

Then force a *real* sanity-check failure by hand-editing the CLI to mis-wire the cross-check — replace the `msft_final = msft_prv_eps(spec)` call with `msft_final = opacus_final * 2.0` and re-run:

```bash
python3 audit_log.py \
  --run-id intentional-cross-check-mismatch \
  --sampling-rate 0.00125 --noise-multiplier 1.1 \
  --steps-per-epoch 800 --n-epochs 50 \
  --target-delta 1e-6 \
  --git-sha x --data-sha256 x --run-timestamp x
```

**Expected:**

```
...
Sanity checks:
  [PASS] monotonicity_in_T: ...
  [PASS] monotonicity_in_sigma: ...
  [PASS] monotonicity_in_q: ...
  [FAIL] cross_library_agreement_within_10pct: opacus_prv=4.0X, msft_prv=8.0X, rel_diff=50.000%: False
  [PASS] degenerate_cases: ...

RESULT: audit log has failing sanity checks; release blocked.
```

Exit code is `1`. This is the CI merge-blocker pattern chapter 09 names for the release-package linter workflow — a release whose cross-check accountant disagrees by more than 10 % is a release where either (a) one accountant has a bug, (b) the mechanism parameters you fed one of them differs, or (c) a sampling-assumption mismatch (Poisson vs. shuffled) is corrupting one of the two (chapter 02's exact list). All three have happened in the wild and all three should block a merge, not be silently quoted.

Revert the hand edit before moving on.

## Step 5 — Write the test suite

Open `test_audit_log.py` and paste:

```python
"""Tests for the DP-SGD audit-log producer.

Correctness strategy: we test the schema shape (chapter 09), the sanity-
check contract (chapter 02), the monotonicity-in-sigma / monotonicity-in-T
invariants directly (not via the sanity-check function — we want an
independent assertion), and the CLI exit codes.
"""
import json
import subprocess
import sys
from pathlib import Path

import pytest

from audit_log import (
    MechanismSpec,
    SanityResult,
    check_cross_library_agreement,
    check_degenerate_cases,
    check_monotonic_in_q,
    check_monotonic_in_sigma,
    check_monotonic_in_T,
    main,
    msft_prv_eps,
    opacus_prv_trace,
)


REFERENCE_SPEC = MechanismSpec(
    sampling_rate=0.00125,
    noise_multiplier=1.1,
    clipping_norm=1.0,
    steps_per_epoch=800,
    n_epochs=10,                         # shorter than chapter-05 example
    target_delta=1e-6,                   # so tests run under 30s
    neighbouring_relation="add_or_remove_one_record",
    granularity="record_level",
)


# --- Accountant invariants (independent of the sanity-check wrapper) ------


def test_epsilon_is_monotonic_in_T():
    """Chapter 02 invariant #1 — not via the SanityResult wrapper."""
    short = MechanismSpec(**{**REFERENCE_SPEC.__dict__, "n_epochs": 2})
    long = MechanismSpec(**{**REFERENCE_SPEC.__dict__, "n_epochs": 10})
    eps_short = opacus_prv_trace(short)[-1].epsilon_at_delta
    eps_long = opacus_prv_trace(long)[-1].epsilon_at_delta
    assert eps_short < eps_long


def test_epsilon_is_non_increasing_in_sigma():
    """Chapter 02 invariant #2."""
    low_noise = MechanismSpec(**{**REFERENCE_SPEC.__dict__, "noise_multiplier": 0.7})
    high_noise = MechanismSpec(**{**REFERENCE_SPEC.__dict__, "noise_multiplier": 2.0})
    eps_low = opacus_prv_trace(low_noise)[-1].epsilon_at_delta
    eps_high = opacus_prv_trace(high_noise)[-1].epsilon_at_delta
    assert eps_high < eps_low


def test_cross_library_agreement_on_reference_spec():
    """Chapter 02 invariant #4 — the two PRV implementations should agree."""
    opacus_eps = opacus_prv_trace(REFERENCE_SPEC)[-1].epsilon_at_delta
    msft_eps = msft_prv_eps(REFERENCE_SPEC)
    rel = abs(opacus_eps - msft_eps) / max(opacus_eps, msft_eps)
    assert rel < 0.10, (
        f"PRV cross-check disagreement {rel:.1%} exceeds the 10% "
        f"chapter-02 tolerance: opacus={opacus_eps:.4f}, msft={msft_eps:.4f}"
    )


# --- SanityResult contract --------------------------------------------------


def test_sanity_results_carry_name_and_detail():
    results = [
        check_monotonic_in_T(REFERENCE_SPEC),
        check_monotonic_in_sigma(REFERENCE_SPEC),
        check_monotonic_in_q(REFERENCE_SPEC),
    ]
    for r in results:
        assert isinstance(r, SanityResult)
        assert r.name
        assert r.detail
        assert r.passed in (True, False)


def test_cross_library_agreement_flags_wide_gap():
    r = check_cross_library_agreement(4.0, 8.0, tolerance_frac=0.10)
    assert not r.passed
    r = check_cross_library_agreement(4.03, 4.05, tolerance_frac=0.10)
    assert r.passed


def test_degenerate_cases_pass_on_reference():
    r = check_degenerate_cases(REFERENCE_SPEC)
    assert r.passed, r.detail


# --- CLI shape --------------------------------------------------------------


def test_main_emits_audit_log_in_chapter_09_schema(tmp_path):
    rc = main([
        "--run-id", "test-shape",
        "--out-dir", str(tmp_path),
        "--sampling-rate", "0.00125",
        "--noise-multiplier", "1.1",
        "--steps-per-epoch", "200",       # shorter for CI speed
        "--n-epochs", "5",
        "--target-delta", "1e-6",
        "--git-sha", "deadbeef",
        "--data-sha256", "cafef00d",
        "--run-timestamp", "2026-12-18T10:00:00Z",
    ])
    assert rc == 0
    out = tmp_path / "test-shape"
    audit = json.loads((out / "audit-log.json").read_text())
    # Chapter 09 schema: top-level fields
    for key in [
        "run_id", "git_sha_of_training_code", "data_sha256",
        "run_timestamp", "mechanism", "accountant", "cross_check_accountant",
        "mechanism_params", "neighbouring_relation", "granularity",
        "epochs", "final_claim", "sanity_checks", "sanity_check_details",
    ]:
        assert key in audit, f"missing top-level field {key}"
    # Chapter 01 discipline: (epsilon, delta) travels as a pair
    assert set(audit["final_claim"]) == {"epsilon", "delta"}
    # Chapter 02 discipline: cross-check accountant is named + versioned
    assert audit["cross_check_accountant"]["library"] == "prv_accountant"
    assert audit["cross_check_accountant"]["version"]
    assert audit["accountant"]["library"] == "opacus"
    # Chapter 02 discipline: five sanity checks all present
    expected_sanity = {
        "monotonicity_in_T", "monotonicity_in_sigma", "monotonicity_in_q",
        "cross_library_agreement_within_10pct", "degenerate_cases",
    }
    assert set(audit["sanity_checks"]) == expected_sanity
    # Chapter 02 discipline: per-epoch trace exists, non-decreasing in epoch
    eps_series = [e["epsilon_at_delta"] for e in audit["epochs"]]
    assert eps_series == sorted(eps_series), "per-epoch epsilon must be non-decreasing"


def test_main_exits_nonzero_on_sanity_failure(tmp_path, monkeypatch):
    """Simulate a cross-check failure by monkey-patching msft_prv_eps to
    return a wildly different number. Chapter 02's 10% tolerance should
    fire; the CLI must exit 1."""
    import audit_log
    monkeypatch.setattr(
        audit_log, "msft_prv_eps", lambda spec: 999.0,
    )
    rc = audit_log.main([
        "--run-id", "test-sanity-fail",
        "--out-dir", str(tmp_path),
        "--sampling-rate", "0.00125",
        "--noise-multiplier", "1.1",
        "--steps-per-epoch", "200",
        "--n-epochs", "5",
        "--target-delta", "1e-6",
        "--git-sha", "x", "--data-sha256", "x", "--run-timestamp", "x",
    ])
    assert rc == 1
    audit = json.loads(
        (tmp_path / "test-sanity-fail" / "audit-log.json").read_text()
    )
    assert audit["sanity_checks"]["cross_library_agreement_within_10pct"] == "fail"
```

Run the suite:

```bash
pytest -q test_audit_log.py
```

**Expected:** all tests pass. The suite takes ~15–30 seconds because PRV composition at `T = 40,000` is non-trivial — the reference spec in `test_cross_library_agreement_on_reference_spec` is the dominant cost.

## Step 6 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the release you will defend.

- **Add a third accountant for triangulation.** Wire in Google's `dp_accounting.rdp.RdpAccountant` as a second cross-check (chapter 02's family tree). Record it as a second entry in `cross_check_accountant` (upgrade the field to a list). Add a test that all three agree to within 10 % on the reference spec. Chapter 02's "cross-library agreement" paragraph is the source.
- **Add the group-privacy user-level ε.** For a user with mean `k` records, add a `user_level_epsilon_approx` field computed as the record-level ε under the group-privacy transform (chapter 01's 50-records-per-user worked example). The release package can then quote the record-level ε and the approximate user-level ε side by side with a `k_source` field naming where the `k` estimate came from. Chapter 01's "user-level amplification" and chapter 05's "per-release vs lifetime" paragraph justify this.
- **Add an accountant-state-restore sanity check.** Simulate a checkpoint resume: run `T/2` steps, serialise the accountant state with `pickle` (or `.state_dict()`), restore into a fresh accountant, run the remaining `T/2`, and assert the final ε matches the full-`T` run to within numerical noise. Chapter 03's failure mode #6 ("Accountant state not restored after resume — Silent; your model may be at ε = 8 and your log says ε = 4. Add a unit test on the audit log that epsilon_at_delta[t] is non-decreasing after a resume.") is the source.
- **Add a release-package pointer.** Emit a `release-package-pointers.md` in the output directory listing the other five chapter-09 files the audit log expects as siblings (`claim.md`, `utility-eval.md`, `threat-model.md`, `engineering-attestations.md`, `manifests/{mechanism.json, dataset.datasheet.md, release.metadata.yaml}`) with a "status: not-yet-authored" line for each. The linter from exercise 08 can then cross-reference this. Chapter 09's "six-file release package" section is the source.

Add the extension + a corresponding pytest coverage, and re-run `pytest -q test_audit_log.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 audit_log.py --run-id reference-mod-106-ch05-example --sampling-rate 0.00125 --noise-multiplier 1.1 --steps-per-epoch 800 --n-epochs 50 --target-delta 1e-6 --git-sha synthetic --data-sha256 synthetic --run-timestamp 2026-12-18T10:00:00Z` emits `artefacts/reference-mod-106-ch05-example/audit-log.json` and `sanity-checks.json`, prints a per-epoch trace plus the five sanity-check verdicts, and exits `0`.
- [ ] The emitted `audit-log.json`'s `cross_check_accountant.final_epsilon_at_delta` is within 10 % of `accountant.final_epsilon_at_delta` — the chapter-02 "agreement to within 5 % is normal; disagreement > 10 % is a bug" invariant holds on the reference spec.
- [ ] A hand-induced cross-check mismatch (Step 4) produces a `FAIL` row and exit code `1` — the CI-gate pattern from chapter 09 fires correctly.
- [ ] `pytest -q test_audit_log.py` is green, including the Step 6 extension's test.
- [ ] You can state, without rereading chapters 02 and 09, (a) why the cross-check accountant is in the audit log rather than only in a comparison report (the audit log is replayable by a reviewer; a stale separate report is not), (b) why `granularity` and `neighbouring_relation` are fields that travel with the final ε (chapter 01: "'ε = 4' with no granularity is a reportable number that is not actually interpretable"; chapter 09's anti-pattern list has "claim.md quotes an ε without a granularity" as auto-reject), and (c) why the sanity-check failure blocks a merge rather than just logging a warning (chapter 09: the linter is a CI gate on every release-package commit; "track the linter's pass rate over time as a release-process KPI").

Keep the folder — this harness is the measurement artifact that chapter 09's release-package linter consumes, chapter 05's model-card template quotes directly from `final_claim`, and exercise 08's release-package drill composes with the other five files.
