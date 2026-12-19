# Lab 02 — DP-FL Round-Composition Tracker, Participation-Cap Enforcer, and Release-Stanza Emitter

**Duration:** ~75 minutes · **Primary chapter:** 05 (secondary: 02, 06, 08) · **Output:** a runnable Python CLI + a committed pytest suite + a chapter-05 DP-FL stanza for one pinned deployment configuration

## Objective

Chapter 05 teaches two things that an auditor will ask you to defend: (a) the DP-FL **granularity** choice (record / user / client) tied to the threat model, and (b) the **composition cost across rounds** as a function of round count `T` and sampling rate `q`. Chapter 05's dominant lever is `q`: cross-device `q ≈ 10⁻⁵` buys thousands of rounds at modest ε; cross-silo `q = 1` spends full ε every round. Chapter 05 also binds chapter 02's client-selection section to a hard rule: "The per-round sampling rate is maintained uniform across rounds and the accountant assumes uniform Poisson-with-replacement sampling; non-uniform selection would invalidate the quoted ε." For user-level DP in cross-device, chapter 05 names the **participation cap** — "each user may contribute to at most `M` rounds over the lifetime of the deployment, enforced on the client" — as the mechanism that bounds a single user's exposure and makes the cross-round composition tractable. Chapter 06's cross-round MIA section depends on the same cap.

This lab builds the privacy-engineer-side artifact those chapters assume on the output side: the CLI that consumes a DP-FL mechanism specification `(q, σ, T, δ, M)` plus a per-round participation stream (user_id → round_number), computes per-round and lifetime ε under Opacus's `RDPAccountant`, enforces the participation cap, and emits:

- The **per-round ε trace** at the target δ (chapter 05's "persist the accountant state" discipline applied to tracking, not just serialisation).
- The **lifetime ε** after composition of all simulated rounds.
- A **participation-cap verdict** listing any users who breached `M`.
- A **chapter-05-shaped DP-FL stanza** (granularity, mechanism, parameters, accountant name, round-level + lifetime ε, composition note, attestations).
- A **merge-blocker exit code** if the lifetime ε exceeds a configurable budget *or* if the participation cap is breached (the two gate conditions chapter 05 names as release-blockers).

This lab is **not** a replacement for exercise 05 (which compares record-level, user-level, and client-level DP-FL on a trained model end-to-end). Exercise 05 is the three-granularity comparison on real training; this lab is the composition-tracking + cap-enforcement CI artefact that persists one pinned configuration's claim in the chapter-05 release-package shape. Nothing in this lab trains a model — the ε is computed from the mechanism spec alone, and participation is simulated from a user-id stream.

## Prerequisites

- Chapter 02 (FedAvg / FedProx, client-selection as a privacy decision), chapter 05 (DP-FL granularity, composition, participation cap, DP-FL stanza), and chapter 06 (cross-round MIA, why the cap matters empirically) read.
- Chapter 08 (boundary to `ai-infra-mlops`, handshake 2 on accountant checkpoint persistence) read.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `opacus` and `pytest`:

  ```bash
  pip install 'opacus>=1.5.0' pytest
  ```

  Opacus brings in a sizable PyTorch dependency; that is expected. No GPU is needed — we only touch the `RDPAccountant`. Chapter 05 names Opacus's accountant (via `DPFedAvgFixed` / `DPFedAvgAdaptive` strategies in Flower) as the canonical Flower-side path; chapter 02 maps libraries to accountants.
- A scratch folder you can commit into or throw away — this lab writes about ~280 lines of Python plus a handful of JSON fixtures.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-dp-fl/{artefacts,fixtures} && cd lab02-dp-fl
touch dp_fl_tracker.py test_dp_fl_tracker.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `dp_fl_tracker.py`, `test_dp_fl_tracker.py`.

## Step 2 — Author the tracker and enforcer

Open `dp_fl_tracker.py`. The file has five sections: the config dataclass, the accountant wrapper, the cap enforcer, the stanza emitter, and the CLI. Paste:

```python
"""DP-FL round-composition tracker and participation-cap enforcer.

Consumes a DP-FL mechanism spec (q, sigma, T, delta, M) + a per-round
participation stream (user_id -> round_number), computes per-round and
lifetime epsilon under Opacus RDPAccountant, enforces the per-user
participation cap M, and emits the chapter-05 DP-FL stanza.

Chapter 05: 'persist the accountant state on every server-side
checkpoint. If the server restarts mid-training and resumes without the
accountant state, you either over-spend budget or your reported epsilon
is wrong.' This file is the tracker side — it steps the accountant
per round and writes the trace into the stanza.

Chapter 05's composition note: 'The per-round sampling rate is
maintained uniform across rounds and the accountant assumes uniform
Poisson-with-replacement sampling; non-uniform selection would
invalidate the quoted epsilon.' The participation-cap enforcer is the
check that keeps the user-level DP claim coherent (chapter 06's
cross-round MIA section depends on the same cap).

No model is trained here. epsilon is computed from the mechanism spec
alone; participation is a stream the caller provides.
"""
from __future__ import annotations

import argparse
import json
import sys
from collections import Counter
from dataclasses import asdict, dataclass, field
from pathlib import Path

import opacus
from opacus.accountants import RDPAccountant


# --- Config ----------------------------------------------------------------


@dataclass(frozen=True)
class DPFLSpec:
    """Chapter 05's DP-FL stanza inputs.

    granularity is the neighbouring-relation unit; the released epsilon is
    *relative to this granularity*. Chapter 05 is explicit that the
    release package must state which neighbouring relation epsilon is
    quoted for.
    """
    granularity: str                      # "record_level" | "user_level" | "client_level"
    mechanism: str                        # "server_side_dp_clip_and_noise" | "distributed_dp_inside_sa" | "client_side_dp_sgd"
    sampling_rate: float                  # q
    noise_multiplier: float               # sigma
    clipping_norm: float                  # C
    n_rounds: int                         # T
    target_delta: float                   # delta
    participation_cap: int                # M; per-user round cap over lifetime
    fl_shape: str                         # "cross_device" | "cross_silo" | "enterprise_fleet"


@dataclass
class RoundTrace:
    round_number: int
    cum_rounds: int
    epsilon_at_delta: float
    participants: int


@dataclass
class CapVerdict:
    cap: int
    violators: list[tuple[str, int]]       # (user_id, observed_round_count)
    max_participation_observed: int
    unique_users: int
    total_participation_events: int


# --- Accountant ------------------------------------------------------------


def compose_epsilon_trace(spec: DPFLSpec) -> list[RoundTrace]:
    """Opacus RDPAccountant — step once per round at sampling rate q.

    Chapter 05: 'The server's privacy accountant accumulates across
    rounds. A 10,000-round training run with per-round (epsilon_round,
    delta_round) composes via RDP / PRV accountant ... to a (potentially
    much tighter than linear) final (epsilon, delta).' We use RDP here
    because Opacus exposes it directly for FL use (community Flower DP
    strategies default to RDP; chapter 02's library mapping confirms).
    """
    acct = RDPAccountant()
    trace: list[RoundTrace] = []
    for r in range(1, spec.n_rounds + 1):
        acct.step(noise_multiplier=spec.noise_multiplier,
                  sample_rate=spec.sampling_rate)
        eps = float(acct.get_epsilon(delta=spec.target_delta))
        trace.append(RoundTrace(
            round_number=r,
            cum_rounds=r,
            epsilon_at_delta=eps,
            participants=0,                # filled in by the caller later
        ))
    return trace


# --- Participation cap enforcer --------------------------------------------


def enforce_participation_cap(
    participation_stream: list[tuple[str, int]], cap: int,
) -> CapVerdict:
    """Count rounds per user_id; flag violators with count > cap.

    Chapter 05: 'Participation-capped selection. A cross-device best
    practice: each client may participate in at most M rounds over the
    lifetime of the training run. This bounds a single user's total
    exposure for user-level DP composition. Flower does not enforce this
    out of the box; you own the cap in a stateful strategy.'

    Chapter 06: cross-round MIA attacker's AUC rises with the number of
    rounds a target client appears in; the cap bounds the MIA attacker
    directly.
    """
    counts: Counter[str] = Counter()
    for user_id, _round_number in participation_stream:
        counts[user_id] += 1
    violators = sorted(
        [(uid, n) for uid, n in counts.items() if n > cap],
        key=lambda pair: (-pair[1], pair[0]),
    )
    return CapVerdict(
        cap=cap,
        violators=violators,
        max_participation_observed=max(counts.values()) if counts else 0,
        unique_users=len(counts),
        total_participation_events=sum(counts.values()),
    )


def attach_participation_counts_to_trace(
    trace: list[RoundTrace], participation_stream: list[tuple[str, int]],
) -> list[RoundTrace]:
    """Fill in RoundTrace.participants from the observed stream."""
    per_round: Counter[int] = Counter(r for _, r in participation_stream)
    return [
        RoundTrace(t.round_number, t.cum_rounds, t.epsilon_at_delta,
                   participants=per_round.get(t.round_number, 0))
        for t in trace
    ]


# --- Stanza emitter --------------------------------------------------------


def emit_dp_fl_stanza(
    out_dir: Path, run_id: str, spec: DPFLSpec, trace: list[RoundTrace],
    cap: CapVerdict, budget_epsilon: float,
) -> dict:
    """Chapter 05 release-package DP-FL stanza shape."""
    lifetime_epsilon = trace[-1].epsilon_at_delta if trace else 0.0
    budget_ok = lifetime_epsilon <= budget_epsilon
    cap_ok = len(cap.violators) == 0
    stanza = {
        "run_id": run_id,
        "granularity": spec.granularity,
        "granularity_justification_prompt": (
            "One sentence tying the granularity to the threat model. "
            "Chapter 05: 'defend the choice in the release package'."
        ),
        "mechanism": spec.mechanism,
        "parameters": {
            "clip_norm_C": spec.clipping_norm,
            "noise_multiplier_sigma": spec.noise_multiplier,
            "sampling_rate_q": spec.sampling_rate,
            "n_rounds_T": spec.n_rounds,
            "target_delta": spec.target_delta,
            "participation_cap_M": spec.participation_cap,
            "fl_shape": spec.fl_shape,
        },
        "accountant": {
            "name": "RDPAccountant",
            "library": "opacus",
            "version": opacus.__version__,
            "composes": "roughly sqrt(T) under advanced composition; "
                        "tighter under PRV. See chapter 05 'composition cost'.",
        },
        "epsilon": {
            "round_1": trace[0].epsilon_at_delta if trace else None,
            "lifetime": lifetime_epsilon,
            "at_delta": spec.target_delta,
        },
        "composition_note": (
            "The per-round sampling rate is maintained uniform across "
            "rounds and the accountant assumes uniform Poisson-with-"
            "replacement sampling; non-uniform selection would "
            "invalidate the quoted epsilon (chapter 05)."
        ),
        "participation": {
            "cap_M": cap.cap,
            "unique_users": cap.unique_users,
            "total_events": cap.total_participation_events,
            "max_participation_observed": cap.max_participation_observed,
            "violators": [
                {"user_id": uid, "rounds": n} for uid, n in cap.violators
            ],
        },
        "attestations": [
            "accountant state persisted on every server checkpoint",
            "participation cap enforced on client side with server-side "
            "verification log",
            "DP noise addition is server-side; no debug path exists that "
            "logs pre-noise aggregates",
            "mechanism parameters pinned per training run",
            "client selection is uniform-random (or stratified by a non-"
            "sensitive attribute); data-dependent selection would re-"
            "derive the DP claim",
        ],
        "gate": {
            "budget_epsilon": budget_epsilon,
            "lifetime_vs_budget": "pass" if budget_ok else "fail",
            "participation_cap": "pass" if cap_ok else "fail",
            "verdict": "pass" if (budget_ok and cap_ok) else "fail",
        },
        "handshake_2_ownership": {
            "privacy_engineer_owns": [
                "attestation accountant state is in every checkpoint",
                "test that resumed run continues accountant correctly",
                "escalation path if the test fails",
            ],
            "ai_infra_mlops_owns": [
                "checkpointing mechanism",
                "checkpoint storage",
                "restart orchestration",
            ],
            "joint_sign_off": [
                "restart runbook: a restart that does not verify the "
                "accountant state is a privacy incident",
            ],
        },
        "trace_per_round": [asdict(t) for t in trace],
    }
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / "dp-fl-stanza.json").write_text(
        json.dumps(stanza, indent=2, sort_keys=True) + "\n", encoding="utf-8",
    )
    return stanza


# --- CLI -------------------------------------------------------------------


def load_participation_stream(path: Path) -> list[tuple[str, int]]:
    data = json.loads(path.read_text())
    assert isinstance(data, list), (
        "Participation stream JSON must be a list of {user_id, round} rows."
    )
    stream: list[tuple[str, int]] = []
    for row in data:
        stream.append((str(row["user_id"]), int(row["round"])))
    return stream


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--run-id", required=True)
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument("--granularity", required=True,
                    choices=["record_level", "user_level", "client_level"])
    ap.add_argument("--mechanism", required=True,
                    choices=["server_side_dp_clip_and_noise",
                             "distributed_dp_inside_sa",
                             "client_side_dp_sgd"])
    ap.add_argument("--fl-shape", required=True,
                    choices=["cross_device", "cross_silo", "enterprise_fleet"])
    ap.add_argument("--sampling-rate", type=float, required=True, help="q.")
    ap.add_argument("--noise-multiplier", type=float, required=True, help="sigma.")
    ap.add_argument("--clipping-norm", type=float, default=1.0, help="C.")
    ap.add_argument("--n-rounds", type=int, required=True, help="T.")
    ap.add_argument("--target-delta", type=float, required=True)
    ap.add_argument("--participation-cap", type=int, required=True, help="M.")
    ap.add_argument("--budget-epsilon", type=float, required=True,
                    help="CI gate: fail if lifetime epsilon exceeds this.")
    ap.add_argument("--participation-stream", type=Path, required=True,
                    help="JSON list of {user_id, round} rows.")
    args = ap.parse_args(argv)

    spec = DPFLSpec(
        granularity=args.granularity,
        mechanism=args.mechanism,
        sampling_rate=args.sampling_rate,
        noise_multiplier=args.noise_multiplier,
        clipping_norm=args.clipping_norm,
        n_rounds=args.n_rounds,
        target_delta=args.target_delta,
        participation_cap=args.participation_cap,
        fl_shape=args.fl_shape,
    )

    stream = load_participation_stream(args.participation_stream)
    # Sanity: no participation references a round beyond T.
    out_of_range = [r for _, r in stream if r < 1 or r > spec.n_rounds]
    if out_of_range:
        print(f"error: {len(out_of_range)} participation rows reference rounds "
              f"outside [1, {spec.n_rounds}].")
        return 2

    trace = compose_epsilon_trace(spec)
    trace = attach_participation_counts_to_trace(trace, stream)
    cap = enforce_participation_cap(stream, spec.participation_cap)

    out = args.out_dir / args.run_id
    stanza = emit_dp_fl_stanza(
        out, args.run_id, spec, trace, cap,
        budget_epsilon=args.budget_epsilon,
    )

    print(f"Run: {args.run_id}")
    print(f"Granularity: {spec.granularity}, Mechanism: {spec.mechanism}")
    print(f"Spec: q={spec.sampling_rate}, sigma={spec.noise_multiplier}, "
          f"T={spec.n_rounds}, delta={spec.target_delta}, M={spec.participation_cap}")
    print(f"Lifetime epsilon: {stanza['epsilon']['lifetime']:.4f} "
          f"at delta = {spec.target_delta:.1e} "
          f"(budget: {args.budget_epsilon:.4f})")
    print(f"Round 1 epsilon: {stanza['epsilon']['round_1']:.4f}")
    print(f"Participation: {cap.unique_users} unique users, "
          f"{cap.total_participation_events} events, "
          f"max observed = {cap.max_participation_observed} "
          f"(cap M = {cap.cap})")
    if cap.violators:
        print(f"Cap violators ({len(cap.violators)}): "
              f"{cap.violators[:5]}{'...' if len(cap.violators) > 5 else ''}")
    print(f"Gate verdicts: "
          f"lifetime_vs_budget = {stanza['gate']['lifetime_vs_budget'].upper()}, "
          f"participation_cap = {stanza['gate']['participation_cap'].upper()}, "
          f"overall = {stanza['gate']['verdict'].upper()}")
    print(f"Artefact: {out / 'dp-fl-stanza.json'}")

    return 0 if stanza["gate"]["verdict"] == "pass" else 1


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~280 lines. Read it end-to-end before running — every field in the stanza is annotated to the chapter-05 line it implements.

## Step 3 — Generate a cross-device participation stream

Write a small helper that generates a cross-device participation stream: `K = 100_000` users, `T = 1000` rounds, per-round cohort `k ≈ q · K = 100` at `q = 0.001`, with each user capped at `M = 10` rounds over the lifetime.

```bash
python3 - <<'PY'
import json, random
random.seed(42)
K = 100_000          # user population
T = 1000              # rounds
q = 0.001             # sampling rate
M = 10                # per-user cap

stream = []
# Each user's participation history: pick up to M rounds uniformly without replacement.
for uid in range(K):
    user = f"u-{uid:06d}"
    expected_rounds = int(round(q * T))        # ~ q * T = 1 round per user on average
    # Draw from a geometric-flavoured distribution so a long tail of users
    # participates more than once (but still <= M).
    n = min(M, max(0, int(random.gauss(expected_rounds, 1.0))))
    if n > 0:
        rounds = random.sample(range(1, T + 1), k=n)
        for r in rounds:
            stream.append({"user_id": user, "round": r})

random.shuffle(stream)
open("fixtures/stream-cross-device.json", "w").write(json.dumps(stream))
print(f"wrote fixtures/stream-cross-device.json with {len(stream)} events "
      f"from {K} users over {T} rounds")
PY
```

**Expected:** `wrote fixtures/stream-cross-device.json with ~100000 events from 100000 users over 1000 rounds` (the exact count depends on the Gaussian draws).

Now run the tracker against the cross-device spec:

```bash
python3 dp_fl_tracker.py \
  --run-id cross-device-M10 \
  --granularity user_level \
  --mechanism distributed_dp_inside_sa \
  --fl-shape cross_device \
  --sampling-rate 0.001 \
  --noise-multiplier 1.1 \
  --clipping-norm 1.0 \
  --n-rounds 1000 \
  --target-delta 1e-6 \
  --participation-cap 10 \
  --budget-epsilon 4.0 \
  --participation-stream fixtures/stream-cross-device.json
```

**Expected shape** (numerical values may drift by a few percent across Opacus versions — chapter 02 says ~5% is normal):

```
Run: cross-device-M10
Granularity: user_level, Mechanism: distributed_dp_inside_sa
Spec: q=0.001, sigma=1.1, T=1000, delta=1e-06, M=10
Lifetime epsilon: 0.XXXX at delta = 1.0e-06 (budget: 4.0000)
Round 1 epsilon: 0.XXXX
Participation: XXXXX unique users, XXXXX events, max observed = X (cap M = 10)
Gate verdicts: lifetime_vs_budget = PASS, participation_cap = PASS, overall = PASS
Artefact: artefacts/cross-device-M10/dp-fl-stanza.json
```

Open `artefacts/cross-device-M10/dp-fl-stanza.json`. The file lands in the chapter-05 DP-FL stanza shape. Three things to check:

- **`granularity` is a top-level field, not a derived note.** Chapter 05's "state the three DP granularities by their neighbouring relations" is the first bullet of the summary — the stanza's job is to make the granularity unmistakable. The `granularity_justification_prompt` field is an authoring reminder, not an auto-filled line — the release-package author still has to write the one-sentence tie to the threat model by hand.
- **`composition_note` is verbatim from chapter 05.** The uniform-sampling assumption is the invariant chapter 02 flagged ("'oracle' or score-conditioned selection breaks the DP amplification argument") and chapter 05 restated. The attestation list above includes the data-dependent-selection rule as a separate line so a reviewer can scan for it directly.
- **`handshake_2_ownership` is the chapter-08 declaration.** The accountant state is in every checkpoint (privacy engineer owns the attestation; mlops owns the bytes). "A restart that does not verify the accountant state is a privacy incident" is the joint-signed runbook line.

## Step 4 — Run against the cross-silo regime and compare

Generate a cross-silo participation stream: `N = 10` silos, `T = 100` rounds, all silos every round (`q = 1`), and a cap `M = T = 100` (no effective cap — chapter 05 names this as the cross-silo regime where "there is no privacy amplification by subsampling at all").

```bash
python3 - <<'PY'
import json
T = 100
silos = [f"silo-{i:02d}" for i in range(10)]
stream = [{"user_id": s, "round": r} for s in silos for r in range(1, T + 1)]
open("fixtures/stream-cross-silo.json", "w").write(json.dumps(stream))
print(f"wrote fixtures/stream-cross-silo.json with {len(stream)} events")
PY
```

Run the tracker:

```bash
python3 dp_fl_tracker.py \
  --run-id cross-silo-q1 \
  --granularity client_level \
  --mechanism server_side_dp_clip_and_noise \
  --fl-shape cross_silo \
  --sampling-rate 1.0 \
  --noise-multiplier 1.1 \
  --clipping-norm 1.0 \
  --n-rounds 100 \
  --target-delta 1e-6 \
  --participation-cap 100 \
  --budget-epsilon 4.0 \
  --participation-stream fixtures/stream-cross-silo.json
```

**Expected:**

```
Run: cross-silo-q1
Granularity: client_level, Mechanism: server_side_dp_clip_and_noise
Spec: q=1.0, sigma=1.1, T=100, delta=1e-06, M=100
Lifetime epsilon: XX.XXXX at delta = 1.0e-06 (budget: 4.0000)
...
Gate verdicts: lifetime_vs_budget = FAIL, participation_cap = PASS, overall = FAIL
```

Exit code is `1`. Compare the two runs:

- **Cross-device lifetime ε is a small number** (well under 1 at `q = 0.001`, `σ = 1.1`, `T = 1000`); the budget passes comfortably. Chapter 05: "In cross-device FL, picking only 100 of 10⁷ eligible clients per round gives `q = 10⁻⁵`, which lets you run thousands of rounds at modest ε."
- **Cross-silo lifetime ε is much larger** at the same σ and a shorter `T`, because `q = 1` removes all privacy amplification by subsampling. Chapter 05: "The round-count budget is strictly tighter for cross-silo, and this is the central reason client-level DP in cross-silo is operationally hard." The stanza's `gate.lifetime_vs_budget = fail` is correct by design — a 10-silo cross-silo design at σ = 1.1 cannot ship at ε ≤ 4 for 100 rounds, and the privacy engineer must escalate: loosen ε, raise σ, cut rounds, or revisit the granularity choice.

Keep both JSON artefacts. The side-by-side is the chapter-05 "sampling rate is the dominant lever" argument in two numbers.

## Step 5 — Watch the participation-cap gate fire

Force a cap violation by replaying a cross-device user into many rounds:

```bash
python3 - <<'PY'
import json
# One user participates in every round for 20 rounds — a cap of M = 10 is breached.
T = 100
stream = [{"user_id": "heavy-user", "round": r} for r in range(1, 21)]
# Add a long tail of compliant users so the stream is realistic.
for uid in range(1000):
    stream.append({"user_id": f"u-{uid:04d}", "round": uid % T + 1})
open("fixtures/stream-cap-violation.json", "w").write(json.dumps(stream))
print(f"wrote fixtures/stream-cap-violation.json with {len(stream)} events")
PY
```

Run the tracker with `M = 10`:

```bash
python3 dp_fl_tracker.py \
  --run-id cap-violation-demo \
  --granularity user_level \
  --mechanism distributed_dp_inside_sa \
  --fl-shape cross_device \
  --sampling-rate 0.001 --noise-multiplier 1.1 --clipping-norm 1.0 \
  --n-rounds 100 --target-delta 1e-6 \
  --participation-cap 10 \
  --budget-epsilon 4.0 \
  --participation-stream fixtures/stream-cap-violation.json
```

**Expected:**

```
Participation: ~XXX unique users, XXX events, max observed = 20 (cap M = 10)
Cap violators (1): [('heavy-user', 20)]
Gate verdicts: lifetime_vs_budget = PASS, participation_cap = FAIL, overall = FAIL
```

Exit code is `1`. This is the chapter-05 + chapter-06 bind in one artefact — a user who participates in 20 rounds has, under the configured user-level DP + cap, spent twice the exposure the DP claim is defending, and cross-round MIA against that user has 2× the training signal. The gate catches it before release.

The remediation chapter 05 names: either (a) fix the client-side cap enforcement (chapter 02's stateful strategy owns this; chapter 08 handshake 2 says the privacy engineer owns the attestation that it is enforced in code), or (b) re-derive the DP claim at the observed `M_max` and raise the reported ε accordingly. The release package does not ship a "cap configured at M = 10 but observed maximum was 20" number without acknowledgment.

## Step 6 — Write the test suite

Open `test_dp_fl_tracker.py` and paste:

```python
"""Tests for the DP-FL tracker and participation-cap enforcer.

Correctness strategy: assert chapter-02 accountant monotonicity invariants
on the RDP trace, confirm the participation enforcer counts correctly on
deterministic streams, and gate-check the CLI exit codes on PASS / FAIL
cases (budget breach, cap breach).
"""
import json
from pathlib import Path

import pytest

from dp_fl_tracker import (
    CapVerdict,
    DPFLSpec,
    RoundTrace,
    attach_participation_counts_to_trace,
    compose_epsilon_trace,
    emit_dp_fl_stanza,
    enforce_participation_cap,
    main,
)


REFERENCE_SPEC = DPFLSpec(
    granularity="user_level",
    mechanism="distributed_dp_inside_sa",
    sampling_rate=0.001,
    noise_multiplier=1.1,
    clipping_norm=1.0,
    n_rounds=200,
    target_delta=1e-6,
    participation_cap=10,
    fl_shape="cross_device",
)


# --- Accountant invariants -------------------------------------------------


def test_lifetime_epsilon_is_monotonic_in_T():
    """Chapter 02 invariant: epsilon is non-decreasing in T at fixed q, sigma."""
    short = DPFLSpec(**{**REFERENCE_SPEC.__dict__, "n_rounds": 50})
    long = DPFLSpec(**{**REFERENCE_SPEC.__dict__, "n_rounds": 200})
    eps_short = compose_epsilon_trace(short)[-1].epsilon_at_delta
    eps_long = compose_epsilon_trace(long)[-1].epsilon_at_delta
    assert eps_short < eps_long


def test_lifetime_epsilon_is_non_increasing_in_sigma():
    """Chapter 02 invariant: epsilon is non-increasing in sigma at fixed q, T."""
    low_noise = DPFLSpec(**{**REFERENCE_SPEC.__dict__, "noise_multiplier": 0.7})
    high_noise = DPFLSpec(**{**REFERENCE_SPEC.__dict__, "noise_multiplier": 2.0})
    eps_low = compose_epsilon_trace(low_noise)[-1].epsilon_at_delta
    eps_high = compose_epsilon_trace(high_noise)[-1].epsilon_at_delta
    assert eps_high < eps_low


def test_lifetime_epsilon_grows_with_q():
    """Chapter 05 'sampling rate is the dominant lever': epsilon grows with q
    at fixed sigma, T."""
    low_q = DPFLSpec(**{**REFERENCE_SPEC.__dict__, "sampling_rate": 1e-4})
    high_q = DPFLSpec(**{**REFERENCE_SPEC.__dict__, "sampling_rate": 1e-2})
    eps_low = compose_epsilon_trace(low_q)[-1].epsilon_at_delta
    eps_high = compose_epsilon_trace(high_q)[-1].epsilon_at_delta
    assert eps_low < eps_high


def test_trace_is_non_decreasing_per_round():
    """Chapter 05: 'per-round privacy loss accumulates'. The RDP trace must
    never decrease."""
    trace = compose_epsilon_trace(REFERENCE_SPEC)
    eps_series = [t.epsilon_at_delta for t in trace]
    assert eps_series == sorted(eps_series)


# --- Participation cap enforcer --------------------------------------------


def test_cap_enforcer_flags_violator():
    stream = [("alice", r) for r in range(1, 16)] + [("bob", r) for r in range(1, 5)]
    verdict = enforce_participation_cap(stream, cap=10)
    assert verdict.violators == [("alice", 15)]
    assert verdict.max_participation_observed == 15
    assert verdict.unique_users == 2


def test_cap_enforcer_passes_when_no_violation():
    stream = [("alice", 1), ("alice", 2), ("bob", 3)]
    verdict = enforce_participation_cap(stream, cap=10)
    assert verdict.violators == []


def test_cap_enforcer_handles_empty_stream():
    verdict = enforce_participation_cap([], cap=10)
    assert verdict.violators == []
    assert verdict.unique_users == 0
    assert verdict.max_participation_observed == 0


def test_attach_participation_counts_fills_in_trace():
    trace = [RoundTrace(r, r, 0.0, participants=0) for r in range(1, 4)]
    stream = [("a", 1), ("b", 1), ("c", 2)]
    filled = attach_participation_counts_to_trace(trace, stream)
    assert [t.participants for t in filled] == [2, 1, 0]


# --- CLI shape --------------------------------------------------------------


def test_cli_pass_case_cross_device(tmp_path):
    # Minimal participation stream — one user per round.
    stream_path = tmp_path / "stream.json"
    stream_path.write_text(json.dumps(
        [{"user_id": f"u-{i}", "round": i + 1} for i in range(50)]
    ))
    rc = main([
        "--run-id", "test-pass",
        "--out-dir", str(tmp_path),
        "--granularity", "user_level",
        "--mechanism", "distributed_dp_inside_sa",
        "--fl-shape", "cross_device",
        "--sampling-rate", "0.001",
        "--noise-multiplier", "1.1",
        "--clipping-norm", "1.0",
        "--n-rounds", "50",
        "--target-delta", "1e-6",
        "--participation-cap", "10",
        "--budget-epsilon", "4.0",
        "--participation-stream", str(stream_path),
    ])
    assert rc == 0
    stanza = json.loads(
        (tmp_path / "test-pass" / "dp-fl-stanza.json").read_text()
    )
    # Chapter 05 stanza shape
    for key in [
        "granularity", "mechanism", "parameters", "accountant", "epsilon",
        "composition_note", "participation", "attestations", "gate",
        "handshake_2_ownership", "trace_per_round",
    ]:
        assert key in stanza, f"missing stanza field {key}"
    # Chapter 05 composition note uses the uniform-sampling language verbatim
    assert "uniform Poisson" in stanza["composition_note"]
    assert "non-uniform selection" in stanza["composition_note"]
    # Chapter 08 handshake-2 roles present
    for role in ["privacy_engineer_owns", "ai_infra_mlops_owns",
                 "joint_sign_off"]:
        assert role in stanza["handshake_2_ownership"]
    # Chapter 05 attestation: accountant state persisted on checkpoint
    assert any(
        "accountant state persisted" in a for a in stanza["attestations"]
    )
    # Chapter 02 attestation: client selection is uniform-random or stratified
    assert any(
        "uniform-random" in a for a in stanza["attestations"]
    )
    assert stanza["gate"]["verdict"] == "pass"


def test_cli_fail_case_budget_breach(tmp_path):
    """Cross-silo at q=1 burns budget; ε easily exceeds a tight budget."""
    stream_path = tmp_path / "stream.json"
    # 10 silos, every one of 50 rounds — cap not relevant here.
    stream_path.write_text(json.dumps([
        {"user_id": f"silo-{i}", "round": r}
        for i in range(10) for r in range(1, 51)
    ]))
    rc = main([
        "--run-id", "test-budget-fail",
        "--out-dir", str(tmp_path),
        "--granularity", "client_level",
        "--mechanism", "server_side_dp_clip_and_noise",
        "--fl-shape", "cross_silo",
        "--sampling-rate", "1.0",
        "--noise-multiplier", "1.1",
        "--clipping-norm", "1.0",
        "--n-rounds", "50",
        "--target-delta", "1e-6",
        "--participation-cap", "50",
        "--budget-epsilon", "1.0",  # deliberately tight
        "--participation-stream", str(stream_path),
    ])
    assert rc == 1
    stanza = json.loads(
        (tmp_path / "test-budget-fail" / "dp-fl-stanza.json").read_text()
    )
    assert stanza["gate"]["lifetime_vs_budget"] == "fail"
    assert stanza["gate"]["participation_cap"] == "pass"


def test_cli_fail_case_cap_breach(tmp_path):
    stream_path = tmp_path / "stream.json"
    # One user participates in every round — 20 rounds; cap = 10.
    stream_path.write_text(json.dumps(
        [{"user_id": "heavy", "round": r} for r in range(1, 21)]
        + [{"user_id": f"u-{i}", "round": (i % 20) + 1} for i in range(100)]
    ))
    rc = main([
        "--run-id", "test-cap-fail",
        "--out-dir", str(tmp_path),
        "--granularity", "user_level",
        "--mechanism", "distributed_dp_inside_sa",
        "--fl-shape", "cross_device",
        "--sampling-rate", "0.001",
        "--noise-multiplier", "1.1",
        "--clipping-norm", "1.0",
        "--n-rounds", "20",
        "--target-delta", "1e-6",
        "--participation-cap", "10",
        "--budget-epsilon", "4.0",
        "--participation-stream", str(stream_path),
    ])
    assert rc == 1
    stanza = json.loads(
        (tmp_path / "test-cap-fail" / "dp-fl-stanza.json").read_text()
    )
    assert stanza["gate"]["participation_cap"] == "fail"
    assert len(stanza["participation"]["violators"]) >= 1
    assert stanza["participation"]["violators"][0]["user_id"] == "heavy"
    assert stanza["participation"]["violators"][0]["rounds"] == 20
```

Run it:

```bash
pytest -q test_dp_fl_tracker.py
```

**Expected:** all tests pass in under 60 seconds. The RDP composition at `T = 200` takes a few seconds per spec; the suite runs several specs back-to-back.

## Step 7 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the deployment you will defend.

- **Add the accountant-state-persistence round-trip test.** Compose `T/2` rounds, serialise the `RDPAccountant` state (via `pickle` or the accountant's own `state_dict`), restore into a fresh accountant, compose the remaining `T/2`, and assert the final ε matches the full-`T` single-shot run to within numerical noise. Chapter 05's "persist and restore the accountant state on checkpoint" and chapter 08's handshake 2 ("test that verifies a resumed run continues the accountant correctly") are the source lines. Emit a `persistence_round_trip_verified: true` field in the stanza when the test passes.
- **Add a PRV accountant cross-check.** Import `prv_accountant.PRVAccountant` (Microsoft) and compute the same lifetime ε; assert agreement to within 10 % (chapter 02's "agreement to within 5 % is normal; disagreement > 10 % is a bug"). Add the cross-check number as a `cross_check_accountant` field in the stanza. This is the chapter-02 cross-library discipline applied inside the FL stanza.
- **Add a granularity ↔ fl_shape sanity check.** When `granularity = "record_level"` and `fl_shape = "cross_device"`, emit a warning line in the CLI output: "Chapter 05: 'Record-level DP in cross-device is almost always wrong. It protects each keystroke separately but leaves a user's aggregate pattern vulnerable to the composition of hundreds of per-record leaks.'" Treat this as a warning, not a gate failure — the design choice may be intentional and the author must still be able to ship it, but the warning forces a documented justification.
- **Add the adaptive-clipping flag.** Add an `--adaptive-clipping` CLI flag; when set, record `clipping_mode: "adaptive"` and a one-line note citing McMahan-Andrew 2019 in the stanza's `parameters` block. Chapter 05's "adaptive clipping — the one tuning trick worth knowing" is the source; the choice is "default in cross-device" per the chapter.

Re-run `pytest -q test_dp_fl_tracker.py` after adding the extension. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 dp_fl_tracker.py --run-id cross-device-M10 --granularity user_level --mechanism distributed_dp_inside_sa --fl-shape cross_device --sampling-rate 0.001 --noise-multiplier 1.1 --clipping-norm 1.0 --n-rounds 1000 --target-delta 1e-6 --participation-cap 10 --budget-epsilon 4.0 --participation-stream fixtures/stream-cross-device.json` emits `artefacts/cross-device-M10/dp-fl-stanza.json` and exits `0` — the cross-device run passes both gates comfortably.
- [ ] The cross-silo run at `q = 1`, `σ = 1.1`, `T = 100`, `budget_epsilon = 4` fails the budget gate with exit code `1` — chapter 05's "no privacy amplification by subsampling" visible in the ε number.
- [ ] The Step-5 cap-violation run fails the participation-cap gate with exit code `1` and the stanza names `heavy-user` as the violator with 20 observed rounds.
- [ ] `pytest -q test_dp_fl_tracker.py` is green, including the Step-7 extension's test.
- [ ] You can state, without rereading chapter 05, (a) why the composition-note's "uniform Poisson" language is load-bearing and not boilerplate (data-dependent client selection invalidates the quoted ε and must re-derive it — chapter 02's client-selection section, chapter 05's composition note), (b) why the participation cap matters for cross-device user-level DP but is a formality for cross-silo at `q = 1` (cross-silo's silos participate every round by design; the cap is cross-device's bound on cross-round MIA and user-level composition), and (c) why "A restart that does not verify the accountant state is a privacy incident" is the joint-signed runbook line (chapter 08 handshake 2 — the accountant-state attestation is yours, the storage is mlops's, and the restart runbook belongs to both).

Keep the folder — this harness is the DP-FL-stanza half of the chapter-05 release package, pairs with lab 01's SA stanza, and is what the DPIA (mod-111) will quote when an auditor asks how the lifetime ε was composed.
