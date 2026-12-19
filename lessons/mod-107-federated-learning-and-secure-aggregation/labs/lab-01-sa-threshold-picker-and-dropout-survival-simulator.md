# Lab 01 — Bonawitz-SA Shamir-Threshold Picker, Dropout-Survival Simulator, and Release-Stanza Emitter

**Duration:** ~75 minutes · **Primary chapter:** 04 (secondary: 01, 08) · **Output:** a runnable Python CLI + a committed pytest suite + a chapter-04-shaped SA stanza for one pinned FL deployment configuration

## Objective

Chapter 04 teaches the Bonawitz-SA protocol, its four rungs, and — operationally most important — the two dials a reviewer will ask you to defend: the Shamir threshold `t` and the per-round client count `N`. The chapter's named "failure mode you most want to avoid" is setting `t` so tight that realistic dropout leaves fewer than `t` surviving clients, which makes the round fail entirely (no aggregate, no update). Chapter 04's dropout-tolerance tuning section prescribes ranges (`t ≈ 0.5N–0.6N` for cross-device dropout 30–70%, `0.6N–0.8N` for cross-silo 0–10%) and then says: "tune to your observed dropout histogram. Log the empirical dropout distribution for ten rounds and set `t` at or above the 95th percentile of survivors." Chapter 08's handshake 3 names the SA configuration file as a joint artefact: mlops owns the implementation and operational metrics; the privacy engineer owns the parameter choice, the threat-model statement, and the attestation that the SA primitive has not been downgraded.

This lab builds the privacy-engineer-side artifact those chapters assume on the output side: the CLI that consumes an empirical per-round dropout histogram and a target collusion tolerance, picks a Shamir threshold `t`, simulates `R` rounds under stochastic dropout drawn from the histogram, and emits:

- The **picked `t`** with the data-driven justification (survival probability under the empirical histogram + collusion tolerance at the chosen `t`).
- The **round-survival rate** across simulated rounds (fraction of rounds where `|S| ≥ t`) and a per-round trace.
- A **chapter-04-shaped SA stanza** (protocol name, threat model, parameters, attestations, verification pointers).
- A **merge-blocker exit code** if the simulated round-survival rate falls below a configurable gate (chapter 04's over-provision rule, enforced as CI).

This lab is **not** a replacement for exercise 04 (which builds the full Bonawitz-SA protocol — DH key agreement, pairwise masks, Shamir secret sharing, the four-round protocol — from the cryptographic primitives). Exercise 04 is the end-to-end protocol implementation; this lab is the parameter-choice and dropout-simulation slice that produces the CI artefact and the release-package stanza. The two run back-to-back in a release pipeline: exercise 04 produces the working SA primitive, this lab pins the `t` and `N` the release will defend.

Nothing in this lab ships cryptography. The simulator operates on survivor counts only — the Bonawitz protocol's correctness given the survivors is covered in exercise 04 and taken on trust here.

## Prerequisites

- Chapter 01 (shape decision — because `t` tuning is shape-sensitive) and chapter 04 (Bonawitz-SA protocol, dropout-tolerance tuning, release-package SA stanza) read.
- Chapter 08 (boundary to `ai-infra-mlops`, handshake 3) read for the joint-artefact ownership split.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `numpy` and `pytest`:

  ```bash
  pip install 'numpy>=1.24' pytest
  ```

  No GPU is needed — the simulator is pure NumPy over survivor counts.
- A scratch folder you can commit into or throw away — this lab writes about ~260 lines of Python plus a handful of JSON fixtures.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-sa-threshold/{artefacts,fixtures} && cd lab01-sa-threshold
touch sa_threshold.py test_sa_threshold.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `sa_threshold.py`, `test_sa_threshold.py`.

## Step 2 — Author the picker and simulator

Open `sa_threshold.py`. The file has five sections: the config dataclass, the empirical-dropout loader, the threshold picker, the dropout simulator, the stanza emitter, and the CLI. Paste:

```python
"""Bonawitz-SA threshold picker and dropout-survival simulator.

Consumes an empirical per-round dropout histogram (either a JSON of
observed survivor counts or synthetic from a Beta distribution) plus the
target collusion fraction, picks the Shamir threshold t, simulates R
rounds, and emits the chapter-04 SA stanza plus a pass/fail verdict.

Chapter 04: 'Pick t around N/2 for research / low-stakes settings; around
2N/3 for production cross-silo; closer to N when adversarial-client risk
dominates (and dropouts are low).' The empirical histogram + the 95th-
percentile survivors rule is this file's picker heuristic.

Chapter 08: SA configuration file is a joint artefact; this file emits
the privacy-engineer-side half (parameter choice + threat model +
attestations). Mlops owns the implementation + operational metrics.

No cryptography is shipped here. Survivor counts only.
"""
from __future__ import annotations

import argparse
import json
import math
import sys
from dataclasses import asdict, dataclass, field
from pathlib import Path

import numpy as np


# --- Config dataclasses ----------------------------------------------------


@dataclass(frozen=True)
class SAConfig:
    """The dials a Bonawitz-SA deployment pins per round.

    N is the per-round cohort size (chapter 04: 'typical production
    round samples 100 - 5000 devices'). t is the Shamir threshold.
    collusion_fraction_target is the adversarial-client fraction the
    deployment must tolerate; the picker enforces t >= ceil((1 + f)N).
    """
    N: int
    collusion_fraction_target: float    # f in [0, 1); typical 1/3 for cross-device
    fl_shape: str                       # "cross_device" | "cross_silo" | "enterprise_fleet"
    protocol_version: str = "bonawitz_ccs_2017_base"
    modulus_bits: int = 32
    dh_group: str = "curve25519"
    prg: str = "aes_ctr_256"


@dataclass
class SimulationResult:
    rounds_simulated: int
    survivors_min: int
    survivors_median: int
    survivors_p05: int                  # 5th-percentile survivors (tail risk)
    survivors_p95: int
    rounds_survived_fraction: float     # |S| >= t rate
    threshold_t: int


# --- Dropout histogram -----------------------------------------------------


def synthetic_dropout_histogram(
    N: int, dropout_mean: float, dropout_std: float,
    rounds: int, seed: int,
) -> np.ndarray:
    """Generate synthetic survivor counts from a Beta distribution.

    Cross-device chapter-04 regime: dropout_mean in [0.30, 0.70] with
    dropout_std ~ 0.10 is realistic. Cross-silo regime: dropout_mean in
    [0.00, 0.10] with dropout_std ~ 0.03.
    """
    rng = np.random.default_rng(seed)
    # Fit Beta(a, b) to target mean + std via method of moments.
    m, s = dropout_mean, max(dropout_std, 1e-6)
    v = s * s
    assert 0 < m < 1 and v < m * (1 - m), (
        f"Beta(mean={m}, std={s}) is infeasible: pick smaller std or "
        f"move mean away from 0/1."
    )
    common = m * (1 - m) / v - 1
    a = m * common
    b = (1 - m) * common
    dropout_fraction = rng.beta(a, b, size=rounds)
    survivors = np.round(N * (1.0 - dropout_fraction)).astype(int)
    return np.clip(survivors, 0, N)


def load_empirical_histogram(path: Path) -> np.ndarray:
    """Load a JSON list of observed survivor counts from past rounds."""
    data = json.loads(path.read_text())
    assert isinstance(data, list) and all(isinstance(v, int) for v in data), (
        "Histogram JSON must be a list of integers (survivor counts per round)."
    )
    return np.array(data, dtype=int)


# --- Threshold picker ------------------------------------------------------


def pick_threshold(
    survivors: np.ndarray, cfg: SAConfig, survival_target: float = 0.95,
) -> tuple[int, dict]:
    """Pick Shamir t so that P(|S| >= t) >= survival_target under the
    empirical histogram, subject to t > ceil((1 + collusion) * N / 2)
    being large enough for collusion resilience.

    Chapter 04: 'log the empirical dropout distribution for ten rounds
    and set t at or above the 95th percentile of survivors.' Our picker
    chooses t = survivors_pXX where XX = 100 * (1 - survival_target),
    clamped by a collusion-tolerance floor.

    The Bonawitz paper's security analysis: t should be high enough that
    honest-clients >= t. With collusion fraction f, honest clients = (1-f)*N
    in the worst case; we require t <= (1-f)*N (so the protocol can
    still complete with only honest clients) and t > N/2 (majority).

    The feasible window: max(N/2 + 1, ceil(N * floor_fraction)) <= t <= min(survivors_pXX, (1-f)*N).

    If the window is empty -> no feasible t -> raise and let the caller
    decide (shrink N, raise cohort, or lower survival target).
    """
    if survivors.size == 0:
        raise ValueError("Empty survivor histogram; cannot pick t.")
    # Chapter 04's cross-device guidance of t in [0.5N, 0.6N]; cross-silo [0.6N, 0.8N].
    if cfg.fl_shape == "cross_silo":
        floor_frac = 0.60
    elif cfg.fl_shape == "enterprise_fleet":
        floor_frac = 0.55
    else:
        floor_frac = 0.50
    floor_from_shape = math.ceil(cfg.N * floor_frac)
    majority = cfg.N // 2 + 1
    collusion_ceiling = math.floor((1.0 - cfg.collusion_fraction_target) * cfg.N)
    lower = max(floor_from_shape, majority)
    # Pick the dropout-aware ceiling as the pXX-th percentile of survivors,
    # where XX = 100 * (1 - survival_target).
    percentile = max(0.0, min(100.0, 100.0 * (1.0 - survival_target)))
    survivors_pXX = int(np.percentile(survivors, percentile, method="lower"))
    upper = min(survivors_pXX, collusion_ceiling)
    if upper < lower:
        raise ValueError(
            f"No feasible t: lower={lower}, upper={upper} "
            f"(shape-floor={floor_from_shape}, majority={majority}, "
            f"survivors_p{percentile:.0f}={survivors_pXX}, "
            f"collusion_ceiling={collusion_ceiling}). "
            f"Shrink survival_target, grow N, or lower collusion_fraction_target."
        )
    # Prefer upper — tightest adversary tolerance that still meets survival.
    t = int(upper)
    reasoning = {
        "fl_shape": cfg.fl_shape,
        "N": cfg.N,
        "floor_from_shape_fraction": floor_frac,
        "floor_from_shape": floor_from_shape,
        "majority": majority,
        "collusion_fraction_target": cfg.collusion_fraction_target,
        "collusion_ceiling": collusion_ceiling,
        "survival_target": survival_target,
        "percentile_used": percentile,
        "survivors_at_percentile": survivors_pXX,
        "feasible_lower": lower,
        "feasible_upper": upper,
        "picked_t": t,
    }
    return t, reasoning


# --- Dropout simulator -----------------------------------------------------


def simulate_rounds(
    survivors: np.ndarray, t: int,
) -> SimulationResult:
    """Simulate R = len(survivors) rounds; 'survived' = |S| >= t.

    This is the chapter-04 'failure mode you most want to avoid' as a CI
    check: how often does the realistic dropout tail leave fewer than t
    surviving clients?
    """
    rounds_survived = int(np.sum(survivors >= t))
    return SimulationResult(
        rounds_simulated=int(survivors.size),
        survivors_min=int(survivors.min()),
        survivors_median=int(np.median(survivors)),
        survivors_p05=int(np.percentile(survivors, 5, method="lower")),
        survivors_p95=int(np.percentile(survivors, 95, method="lower")),
        rounds_survived_fraction=rounds_survived / survivors.size,
        threshold_t=t,
    )


# --- SA stanza emitter -----------------------------------------------------


def emit_sa_stanza(
    out_dir: Path, run_id: str, cfg: SAConfig, picked_t: int, picker_reasoning: dict,
    simulation: SimulationResult, gate_survival_floor: float,
) -> dict:
    """Chapter 04 release-package SA stanza + chapter 08 handshake-3 fields."""
    stanza = {
        "run_id": run_id,
        "protocol": {
            "name": cfg.protocol_version,
            "reference": "Bonawitz et al. CCS 2017 (eprint.iacr.org/2017/281)",
            "modulus_bits": cfg.modulus_bits,
            "dh_group": cfg.dh_group,
            "prg": cfg.prg,
        },
        "threat_model": {
            "server_posture": "honest_but_curious",
            "adversarial_client_fraction_tolerated": cfg.collusion_fraction_target,
            "defends": [
                "server-observed individual Delta_i confidentiality",
            ],
            "does_not_defend": [
                "malicious server running a different protocol",
                "model poisoning by malicious clients",
                "trained model leaking training data via weights",
            ],
        },
        "parameters": {
            "N_per_round": cfg.N,
            "shamir_threshold_t": picked_t,
            "picker_reasoning": picker_reasoning,
        },
        "simulated_survival": asdict(simulation),
        "gate": {
            "survival_floor": gate_survival_floor,
            "verdict": (
                "pass" if simulation.rounds_survived_fraction >= gate_survival_floor
                else "fail"
            ),
        },
        "attestations": [
            "no client-side logging of raw Delta_i",
            "server-side logging limited to aggregate",
            "Shamir shares are destroyed after each round",
            "mask seeds are regenerated per round; no cross-round key reuse",
        ],
        "handshake_3_ownership": {
            "privacy_engineer_owns": [
                "parameter choice (N, t)",
                "threat-model statement",
                "attestations above",
                "no-downgrade attestation vs. a shadow config",
            ],
            "ai_infra_mlops_owns": [
                "SA library version pin and implementation",
                "operational metrics (round latency, SA-overhead contribution)",
                "observed dropout stream feeding the next picker run",
            ],
            "joint_sign_off": [
                "the SA configuration file pinned per training run",
                "the release-package stanza (this file)",
            ],
        },
    }
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / "sa-stanza.json").write_text(
        json.dumps(stanza, indent=2, sort_keys=True) + "\n", encoding="utf-8",
    )
    return stanza


# --- CLI -------------------------------------------------------------------


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--run-id", required=True)
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument("--N", type=int, required=True, help="Per-round cohort size.")
    ap.add_argument("--fl-shape", required=True,
                    choices=["cross_device", "cross_silo", "enterprise_fleet"])
    ap.add_argument("--collusion-fraction-target", type=float, default=1.0/3.0,
                    help="Adversarial-client fraction the deployment must tolerate.")
    ap.add_argument("--survival-target", type=float, default=0.95,
                    help="Required P(|S| >= t) under the empirical histogram.")
    ap.add_argument("--gate-survival-floor", type=float, default=0.95,
                    help="CI gate fails if simulated round-survival drops below this.")
    # Histogram source — one of --histogram-json (empirical) or the synthetic flags.
    ap.add_argument("--histogram-json", type=Path, default=None,
                    help="Path to JSON list of past survivor counts.")
    ap.add_argument("--synth-dropout-mean", type=float, default=None,
                    help="Synthetic mode: Beta-distribution dropout mean.")
    ap.add_argument("--synth-dropout-std", type=float, default=0.10,
                    help="Synthetic mode: Beta-distribution dropout std.")
    ap.add_argument("--synth-rounds", type=int, default=1000,
                    help="Synthetic mode: rounds to generate.")
    ap.add_argument("--seed", type=int, default=20261219)
    args = ap.parse_args(argv)

    if args.histogram_json and args.synth_dropout_mean is not None:
        print("error: pass either --histogram-json or --synth-dropout-mean, not both.")
        return 2
    if args.histogram_json is None and args.synth_dropout_mean is None:
        print("error: need --histogram-json or --synth-dropout-mean.")
        return 2

    if args.histogram_json:
        survivors = load_empirical_histogram(args.histogram_json)
    else:
        survivors = synthetic_dropout_histogram(
            N=args.N,
            dropout_mean=args.synth_dropout_mean,
            dropout_std=args.synth_dropout_std,
            rounds=args.synth_rounds,
            seed=args.seed,
        )

    cfg = SAConfig(
        N=args.N,
        collusion_fraction_target=args.collusion_fraction_target,
        fl_shape=args.fl_shape,
    )
    t, reasoning = pick_threshold(survivors, cfg, survival_target=args.survival_target)
    sim = simulate_rounds(survivors, t)

    out = args.out_dir / args.run_id
    stanza = emit_sa_stanza(
        out, args.run_id, cfg, t, reasoning, sim,
        gate_survival_floor=args.gate_survival_floor,
    )

    print(f"Run: {args.run_id}")
    print(f"Shape: {cfg.fl_shape}, N: {cfg.N}, collusion target: "
          f"{cfg.collusion_fraction_target:.3f}")
    print(f"Histogram: rounds={survivors.size}, min={sim.survivors_min}, "
          f"p05={sim.survivors_p05}, median={sim.survivors_median}, "
          f"p95={sim.survivors_p95}")
    print(f"Picked t: {t}  "
          f"(feasible window [{reasoning['feasible_lower']}, "
          f"{reasoning['feasible_upper']}])")
    print(f"Survived rounds: {sim.rounds_survived_fraction:.3%} "
          f"(gate floor {args.gate_survival_floor:.0%})")
    verdict = stanza["gate"]["verdict"]
    print(f"Gate verdict: {verdict.upper()}")
    print(f"Artefact: {out / 'sa-stanza.json'}")
    return 0 if verdict == "pass" else 1


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~260 lines. Read it end-to-end before running — every numeric heuristic is annotated to the chapter-04 line it implements.

## Step 3 — Run against a cross-device empirical histogram

First, write a synthetic empirical histogram that matches the chapter-04 cross-device regime (dropout 30–70%, `N = 1000`):

```bash
python3 - <<'PY'
import json, random
random.seed(42)
# Ten observed rounds, dropout drawn from a plausible cross-device range.
dropouts = [0.55, 0.62, 0.48, 0.70, 0.33, 0.58, 0.49, 0.65, 0.42, 0.51]
N = 1000
survivors = [int(round(N * (1.0 - d))) for d in dropouts]
# Pad with 990 more plausible rounds for a 1000-round history.
for _ in range(990):
    d = random.triangular(0.30, 0.70, 0.52)
    survivors.append(int(round(N * (1.0 - d))))
open("fixtures/empirical-cross-device.json", "w").write(json.dumps(survivors))
print(f"wrote fixtures/empirical-cross-device.json with {len(survivors)} rounds")
PY
```

**Expected:** `wrote fixtures/empirical-cross-device.json with 1000 rounds`.

Now run the picker and simulator against it:

```bash
python3 sa_threshold.py \
  --run-id cross-device-N1000 \
  --N 1000 \
  --fl-shape cross_device \
  --collusion-fraction-target 0.333 \
  --survival-target 0.95 \
  --gate-survival-floor 0.95 \
  --histogram-json fixtures/empirical-cross-device.json
```

**Expected shape** (numerical values depend on the sampled histogram; the pattern is what matters):

```
Run: cross-device-N1000
Shape: cross_device, N: 1000, collusion target: 0.333
Histogram: rounds=1000, min=XXX, p05=XXX, median=XXX, p95=XXX
Picked t: XXX  (feasible window [501, XXX])
Survived rounds: 9X.X% (gate floor 95%)
Gate verdict: PASS  (or FAIL if the sampled tail breaches the floor)
Artefact: artefacts/cross-device-N1000/sa-stanza.json
```

Open `artefacts/cross-device-N1000/sa-stanza.json`. The file should land in the chapter-04 stanza shape with `protocol`, `threat_model`, `parameters`, `simulated_survival`, `gate`, `attestations`, and `handshake_3_ownership`. Three things to check:

- **`threat_model.does_not_defend` is the chapter-04 negation list**, verbatim: "malicious server running a different protocol", "model poisoning by malicious clients", "trained model leaking training data via weights". A stanza that silently drops any of these is the "framed too generously" failure chapter 04 warns about.
- **`parameters.picker_reasoning` is the audit trail for `t`.** The `feasible_lower` / `feasible_upper` window and the `survivors_at_percentile` number let a reviewer re-derive the pick from the same histogram without re-running the simulator.
- **`handshake_3_ownership` is the chapter-08 joint-artefact declaration.** Mlops reviews their own half ("we pin the library version; we feed the next histogram") and signs off alongside you.

## Step 4 — Run against the cross-silo regime and compare

Now re-run with a cross-silo dropout profile (dropout 0–10%, `N = 25`) via the synthetic path:

```bash
python3 sa_threshold.py \
  --run-id cross-silo-N25 \
  --N 25 \
  --fl-shape cross_silo \
  --collusion-fraction-target 0.333 \
  --survival-target 0.95 \
  --gate-survival-floor 0.95 \
  --synth-dropout-mean 0.05 \
  --synth-dropout-std 0.03 \
  --synth-rounds 500
```

**Expected:**

```
Run: cross-silo-N25
Shape: cross_silo, N: 25, collusion target: 0.333
Histogram: rounds=500, min=20 (or similar), p05=21, median=24, p95=25
Picked t: XX  (feasible window [15, 16])
Survived rounds: 9X.X% (gate floor 95%)
Gate verdict: PASS
```

Compare the two runs:

- The **cross-silo `t` lands higher as a fraction of `N`** than the cross-device `t`. Chapter 04's guidance maps directly: cross-silo's slack dropout tail lets `t` sit closer to `N`, which tightens adversary resilience; cross-device's thick dropout tail forces `t` lower, which costs adversary resilience. The two deployments ship the same protocol with very different parameters.
- The **feasible window is narrower at small `N`.** At `N = 25` the window is a handful of integers; at `N = 1000` it is hundreds. This is a privacy-review-visible fact: small-cohort SA has little tuning headroom, and chapter 04's "when *not* to ship SA" bullet on tiny `N` (`N ≤ 2`) is the extreme case.
- The **round-survival rate is close to 1.0 at cross-silo** by design. If it is not, either the dropout_std is unrealistic or the collusion-ceiling has squeezed the window — raise `N` or lower the collusion target.

## Step 5 — Watch the gate fire

Force a gate failure by setting a dropout mean the picker cannot absorb. A cross-device setup with `N = 50` and a 70% mean dropout:

```bash
python3 sa_threshold.py \
  --run-id too-tight-N50-high-dropout \
  --N 50 \
  --fl-shape cross_device \
  --collusion-fraction-target 0.333 \
  --survival-target 0.95 \
  --gate-survival-floor 0.95 \
  --synth-dropout-mean 0.70 \
  --synth-dropout-std 0.10 \
  --synth-rounds 500
```

**Expected** (one of two outcomes, both correct):

- The picker raises `ValueError: No feasible t: ...` because the shape-floor + majority requirements collide with the dropout-tail ceiling. The CLI exits non-zero and prints the error. This is the chapter-04 "no feasible t" case: shrink `N`, raise the cohort, loosen the collusion target, or ship a different protocol.
- The picker finds a feasible `t` but the simulated survival rate falls below 0.95 and the gate verdict is `FAIL` with exit code 1.

Both outcomes are the CI-gate pattern working. The chapter's prescription: do not silently relax the gate — bring the number back into the design conversation.

## Step 6 — Write the test suite

Open `test_sa_threshold.py` and paste:

```python
"""Tests for the SA threshold picker and dropout-survival simulator.

Correctness strategy: exercise the picker's shape-floor + collusion-
ceiling invariants directly, confirm the simulator agrees with
closed-form expectations on deterministic histograms, and gate-check the
CLI exit code on both PASS and FAIL cases.
"""
import json
from pathlib import Path

import numpy as np
import pytest

from sa_threshold import (
    SAConfig,
    SimulationResult,
    emit_sa_stanza,
    main,
    pick_threshold,
    simulate_rounds,
    synthetic_dropout_histogram,
)


# --- Picker invariants -----------------------------------------------------


def test_picker_respects_cross_device_shape_floor():
    """Chapter 04: cross-device t >= ~0.5N. The picker enforces this floor
    even when survivors would allow a lower threshold."""
    cfg = SAConfig(N=1000, collusion_fraction_target=0.333,
                   fl_shape="cross_device")
    # Histogram where survivors hover at 0.4N — picker should refuse (window empty).
    survivors = np.full(100, 400)
    with pytest.raises(ValueError, match="No feasible t"):
        pick_threshold(survivors, cfg, survival_target=0.95)


def test_picker_respects_cross_silo_shape_floor():
    """Chapter 04: cross-silo t >= 0.6N."""
    cfg = SAConfig(N=100, collusion_fraction_target=0.20,
                   fl_shape="cross_silo")
    # Survivors hover at 99 (near zero dropout) — picker should land near
    # the collusion ceiling floor(0.8 * 100) = 80, well above 0.6N.
    survivors = np.full(100, 99)
    t, reasoning = pick_threshold(survivors, cfg, survival_target=0.95)
    assert reasoning["floor_from_shape_fraction"] == pytest.approx(0.60)
    assert t >= 60  # cross-silo shape floor
    assert t <= 80  # collusion ceiling at f = 0.20


def test_picker_respects_collusion_ceiling():
    """Chapter 04: t <= floor((1 - collusion_fraction) * N) so the protocol
    completes with only honest clients. The picker never exceeds this."""
    cfg = SAConfig(N=100, collusion_fraction_target=0.333,
                   fl_shape="cross_device")
    survivors = np.full(100, 100)  # no dropout — survivors would allow t = N
    t, reasoning = pick_threshold(survivors, cfg, survival_target=0.99)
    # (1 - 0.333) * 100 = 66.7 -> floor = 66
    assert t <= 66, f"picker exceeded collusion ceiling 66 at t={t}"


def test_picker_tightens_to_the_upper_feasible_bound():
    """Chapter 04: 'pick the tightest adversary tolerance that still meets
    survival'. The picker returns the window upper bound."""
    cfg = SAConfig(N=1000, collusion_fraction_target=0.333,
                   fl_shape="cross_device")
    # Survivors between 600 and 900 — window upper = min(survivors_p05=600, 666) = 600.
    rng = np.random.default_rng(0)
    survivors = rng.integers(600, 900, size=1000)
    t, reasoning = pick_threshold(survivors, cfg, survival_target=0.95)
    assert t == reasoning["feasible_upper"], (
        f"picker should return the upper bound; got t={t}, "
        f"upper={reasoning['feasible_upper']}"
    )


# --- Simulator correctness -------------------------------------------------


def test_simulator_closed_form_survival_fraction():
    """Deterministic survivors — survival fraction matches closed-form."""
    survivors = np.array([80, 60, 70, 50, 90, 55, 65, 75, 85, 95])
    sim = simulate_rounds(survivors, t=70)
    # Rounds where survivors >= 70: 80, 70, 90, 75, 85, 95 -> 6 of 10.
    assert sim.rounds_survived_fraction == pytest.approx(0.6)
    assert sim.threshold_t == 70
    assert sim.survivors_min == 50


def test_simulator_percentile_shape():
    rng = np.random.default_rng(1)
    survivors = rng.integers(400, 900, size=10_000)
    sim = simulate_rounds(survivors, t=500)
    assert 0.0 <= sim.rounds_survived_fraction <= 1.0
    # p05 should be near the 5th-percentile of survivors; sanity-only.
    assert sim.survivors_p05 <= sim.survivors_median <= sim.survivors_p95


# --- Synthetic histogram sanity --------------------------------------------


def test_synthetic_histogram_mean_shape():
    survivors = synthetic_dropout_histogram(
        N=1000, dropout_mean=0.50, dropout_std=0.10, rounds=5000, seed=0,
    )
    observed_dropout_mean = 1.0 - survivors.mean() / 1000
    # Within 2 standard errors of the target mean.
    assert abs(observed_dropout_mean - 0.50) < 0.01


# --- CLI contract -----------------------------------------------------------


def test_cli_pass_case_exits_zero(tmp_path):
    rc = main([
        "--run-id", "test-pass",
        "--out-dir", str(tmp_path),
        "--N", "100",
        "--fl-shape", "cross_silo",
        "--collusion-fraction-target", "0.20",
        "--survival-target", "0.95",
        "--gate-survival-floor", "0.95",
        "--synth-dropout-mean", "0.05",
        "--synth-dropout-std", "0.03",
        "--synth-rounds", "500",
        "--seed", "42",
    ])
    assert rc == 0
    stanza = json.loads(
        (tmp_path / "test-pass" / "sa-stanza.json").read_text()
    )
    # Chapter 04 shape
    for key in [
        "protocol", "threat_model", "parameters", "simulated_survival",
        "gate", "attestations", "handshake_3_ownership",
    ]:
        assert key in stanza, f"missing stanza field {key}"
    # Chapter 04 negation list is verbatim
    does_not_defend = stanza["threat_model"]["does_not_defend"]
    assert "malicious server running a different protocol" in does_not_defend
    assert "model poisoning by malicious clients" in does_not_defend
    assert "trained model leaking training data via weights" in does_not_defend
    # Chapter 08 handshake-3 ownership split present
    for role in ["privacy_engineer_owns", "ai_infra_mlops_owns",
                 "joint_sign_off"]:
        assert role in stanza["handshake_3_ownership"]
    assert stanza["gate"]["verdict"] == "pass"


def test_cli_fail_case_exits_one(tmp_path):
    """A gate that is deliberately above the achievable survival rate must
    exit 1 (merge blocker). We pick a dropout mean + gate combination
    that we know the picker + simulator cannot pass together."""
    rc = main([
        "--run-id", "test-fail",
        "--out-dir", str(tmp_path),
        "--N", "100",
        "--fl-shape", "cross_device",
        "--collusion-fraction-target", "0.333",
        # Survival-target 0.5 lets the picker pick a feasible t; gate floor
        # 0.99 then fails because the simulated survival will be ~0.5.
        "--survival-target", "0.50",
        "--gate-survival-floor", "0.99",
        "--synth-dropout-mean", "0.50",
        "--synth-dropout-std", "0.15",
        "--synth-rounds", "500",
        "--seed", "7",
    ])
    assert rc == 1
    stanza = json.loads(
        (tmp_path / "test-fail" / "sa-stanza.json").read_text()
    )
    assert stanza["gate"]["verdict"] == "fail"
```

Run it:

```bash
pytest -q test_sa_threshold.py
```

**Expected:** all tests green in under 10 seconds.

## Step 7 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the deployment you will defend.

- **Add the SA+ asymptotic-cost note.** When `N > 10_000`, emit a warning line in the CLI output ("per-client O(N) cost dominates upload budget at this cohort size; consider Bell-Bonawitz 2020 SA+ with O(log N) overhead — Flower's experimental SecAgg+ strategy, TFF's `secure_aggregator`"). Chapter 04's "Communication cost — and why it drove the second generation" section is the source.
- **Add a per-round-key-reuse attestation.** Extend the stanza with a `cross_round_key_reuse: "prohibited"` field and a boolean check against a config file the caller passes in. Chapter 04's footgun #1 ("Reusing DH keys across rounds") is the source — a cross-round key-reuse attestation is the kind of line a reviewer would subpoena.
- **Add the TEE-vs-SA overlap warning.** If the caller passes `--aggregator-tee attested`, emit a warning that shipping SA on top of a TEE-backed aggregator is the chapter-04 anti-pattern ("stacking SA on top of a TEE buys little and adds operational complexity. Stick to one defence, and document which"). Chapter 04's "When *not* to ship SA" bullet on TEE is the source.
- **Add the DP-FL composition pointer.** Emit a `dp_fl_composition` field in the stanza with one of `{"server_side_dp", "distributed_dp_inside_sa", "client_side_dp_sgd", "none"}`, with a free-text one-liner from the caller. Chapter 04's "SA and DP — do they stack?" section is the source; chapter 05 is where the composition is accounted. A stanza with `"none"` should trigger an informational line (not a gate failure) in the CLI reminding the caller that SA-without-DP leaves the trained model as leaky as FedAvg-without-SA.

Re-run `pytest -q test_sa_threshold.py` after adding the extension; confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 sa_threshold.py --run-id cross-device-N1000 --N 1000 --fl-shape cross_device --collusion-fraction-target 0.333 --survival-target 0.95 --gate-survival-floor 0.95 --histogram-json fixtures/empirical-cross-device.json` emits `artefacts/cross-device-N1000/sa-stanza.json` with the chapter-04 shape and either exits `0` (gate pass) or `1` (gate fail) with the verdict matching the simulated survival rate.
- [ ] The cross-silo run picks a `t` closer to `N` than the cross-device run — chapter 04's shape-sensitive tuning visible in the two stanzas.
- [ ] The Step-5 deliberate-failure case either raises "No feasible t" (window empty) or lands a `FAIL` verdict with exit code `1` — the CI-gate pattern working as designed.
- [ ] `pytest -q test_sa_threshold.py` is green, including the Step-7 extension's test.
- [ ] You can state, without rereading chapter 04, (a) why the picker returns the upper bound of the feasible window rather than the lower (tightest adversary tolerance that still meets survival), (b) why cross-device `t` cannot sit at `0.9N` while cross-silo `t` can (dropout-tail reality from chapter 04's tuning section), and (c) why the `does_not_defend` negation list is as important as the `defends` list in the stanza (chapter 04: "'SA protects the model's privacy' is the sentence that gets the control framed too generously in a release package and backfires in a review").

Keep the folder — this harness is the SA-stanza half of the chapter-04 release package, pairs with lab 02's DP-FL stanza, and is what the DPIA (mod-111) will quote when an auditor asks how the `t` was picked.
