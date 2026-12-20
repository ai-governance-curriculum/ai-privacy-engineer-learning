# Lab 01 — Attestation Policy Verifier, Known-Good Measurement Allow-list, and Release-Stanza Emitter

**Duration:** ~75 minutes · **Primary chapter:** 02 (secondary: 01, 03) · **Output:** a runnable Python CLI + a committed pytest suite + a chapter-02-shaped attestation-policy stanza for one pinned deployment configuration

## Objective

Chapter 02 names three policy failure modes that recur in hastily-built KMS attestation policies: (1) accepting a report without checking the measurement against a finite allow-list, (2) accepting a report without a TCB-version floor, and (3) accepting a report without verifying the `report_data` binding. A fourth, GPU-specific, failure mode appears in the composed CPU+GPU worked example: accepting a CPU attestation without the matching GPU attestation + the CPU↔GPU binding via `report_data`. Chapter 02's acceptance test for a policy is explicit: *"given a correctly-formed attestation report with one tampered field, the verifier rejects it."* If the verifier accepts the tampered report, the policy has a gap.

This lab builds the privacy-engineer-side artefact chapters 01, 02, and 03 assume on the output side: a CLI that consumes a mock SEV-SNP guest attestation report plus an optional NVIDIA H100 CC attestation evidence blob plus a policy file (measurement allow-list, TCB floor, GPU firmware floor, deployment nonce, expected ephemeral public key hash), applies the chapter-02 four-failure-mode checks, and emits:

- The **per-check verdict trace** — one line per check with `pass` / `fail` and the policy field that drove the decision.
- A **self-test matrix** — the verifier re-runs itself against six intentionally tampered copies of the evidence (one field tampered per copy) and confirms each is rejected. This is the chapter-02 acceptance test rendered as a CI gate.
- A **chapter-02-shaped attestation-policy stanza** — the policy snapshot, the measurement allow-list with the audit-trail fields, the TCB floor + review cadence, the KMS integration shape (chapter 03 Shape A / B / C), and the three-failure-mode self-test result.
- A **merge-blocker exit code** if any policy check fails on the real evidence *or* if any tampered copy passes self-test.

This lab is **not** a replacement for exercise 02 (which walks the full AMD SEV-SNP attestation report structure field-by-field with an actual `/dev/sev-guest` device or a `snpguest` reproducer) or exercise 03 (which stands up a NVIDIA H100 CC attestation flow with the `nvtrust` SDK). Those exercises exercise the attester and verifier sides against real evidence; this lab is the relying-party-policy slice that produces the release-package stanza and the CI gate. The three run back-to-back: exercise 02 / 03 produce a real SEV-SNP + H100 CC evidence blob; this lab pins the policy the relying party applies and emits the artefact a DPIA will cite.

Nothing in this lab ships cryptography. The verifier operates on parsed-report fields only; signature verification and VCEK / ARK chain walking are covered in exercise 02 and are taken on trust here.

## Prerequisites

- Chapter 01 (trust model, Intel SGX / SEV-SNP / TDX / H100 CC positioning) and chapter 02 (RATS roles, SEV-SNP report structure, three policy failure modes, composed CPU+GPU policy, measurement allow-list lifecycle) read.
- Chapter 03 (hyperscaler shared-responsibility boundary, Shape A/B/C KMS policies) read for the integration context.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest`:

  ```bash
  pip install 'pytest>=7.0'
  ```

  No cryptography library is needed — the verifier is pure Python over parsed report fields. No GPU and no confidential-computing hardware are needed.
- A scratch folder you can commit into or throw away — this lab writes about ~320 lines of Python plus a handful of JSON fixtures.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-attestation-policy/{artefacts,fixtures} && cd lab01-attestation-policy
touch attestation_policy.py test_attestation_policy.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `attestation_policy.py`, `test_attestation_policy.py`.

## Step 2 — Author the verifier

Open `attestation_policy.py`. The file has six sections: the config dataclass, the evidence loader, the four policy checks, the self-test matrix, the stanza emitter, and the CLI. Paste:

```python
"""Attestation policy verifier for a confidential-AI deployment.

Consumes a mock SEV-SNP guest attestation report (a dict of parsed fields)
and an optional NVIDIA H100 CC attestation evidence blob, applies the
chapter-02 four-failure-mode checks, emits the chapter-02 release-package
stanza, and runs a self-test where each tampered copy of the evidence is
confirmed to be rejected.

Chapter 02: 'given a correctly-formed attestation report with one tampered
field, the verifier rejects it. If the verifier accepts the tampered
report, the policy has a gap.' This file renders that acceptance test as
a CI self-test matrix.

Chapter 02 policy failure modes checked:
  1. Missing measurement allow-list check -> ACCEPT becomes attacker-booted.
  2. Missing TCB-version floor         -> ACCEPT on an unpatched CPU.
  3. Missing report_data binding       -> replay-pairing attack open.
  4. Missing GPU + CPU<->GPU binding   -> prompt leaks at PCIe boundary.

No cryptography is shipped here. Signature verification + VCEK / ARK
chain walking belong to exercise 02 and the production verifier library
(e.g. the snpguest CLI or Azure Attestation). This file is the policy-
side slice.
"""
from __future__ import annotations

import argparse
import copy
import hashlib
import json
import sys
from dataclasses import asdict, dataclass, field
from pathlib import Path


# --- Config dataclasses ----------------------------------------------------


@dataclass(frozen=True)
class AttestationPolicy:
    """The policy dials chapter 02 names as release-gates.

    measurement_allowlist: finite set of SHA-384 hex strings — chapter 02
      'The approved set must be explicit ... a *finite* allow-list of
      measurements, each of which corresponds to an audited image version.'
    tcb_floor: integer; the minimum reported_tcb the policy accepts.
    gpu_firmware_floor: integer; equivalent floor for the H100 CC side.
    deployment_nonce: hex string the client advertises per session.
    expected_ephemeral_pk_hash: SHA-256 hex of the ephemeral public key
      the enclave bound into report_data at launch.
    require_gpu: whether the deployment has a GPU — enforces the chapter-02
      CPU<->GPU composed policy.
    require_debug_off: policy.debug must be 0 for a real TEE.
    policy_review_cadence: metadata for the chapter-02 lifecycle discipline.
    kms_shape: 'aws_nitro' | 'azure_mhsm_skr' | 'self_hosted' — chapter 03.
    """
    measurement_allowlist: tuple[str, ...]
    tcb_floor: int
    gpu_firmware_floor: int
    deployment_nonce: str
    expected_ephemeral_pk_hash: str
    require_gpu: bool = True
    require_debug_off: bool = True
    policy_review_cadence: str = "per_cve_or_quarterly"
    kms_shape: str = "self_hosted"


@dataclass
class CheckResult:
    name: str
    passed: bool
    field_checked: str
    observed: object
    required: object
    chapter_02_failure_mode: int   # 0 = positive check, 1-4 = failure modes above


# --- Evidence loader -------------------------------------------------------


def load_evidence(path: Path) -> dict:
    data = json.loads(path.read_text())
    assert isinstance(data, dict), "evidence must be a JSON object."
    assert "cpu_report" in data, "evidence must contain a 'cpu_report' object."
    return data


def _cpu_binding(nonce: str, pk_hash: str, gpu_binding: str | None) -> str:
    """The chapter-02 report_data binding:
    SHA-256(ephemeral_pk_hash || deployment_nonce || gpu_binding_hex).
    gpu_binding is the GPU attestation EAT's identifier when a GPU is
    present, empty string otherwise."""
    h = hashlib.sha256()
    h.update(bytes.fromhex(pk_hash))
    h.update(bytes.fromhex(nonce))
    if gpu_binding:
        h.update(bytes.fromhex(gpu_binding))
    return h.hexdigest()


# --- The four policy checks -------------------------------------------------


def check_measurement(evidence: dict, policy: AttestationPolicy) -> CheckResult:
    """Chapter 02 Failure 1: measurement must be in the finite allow-list."""
    observed = evidence["cpu_report"].get("measurement")
    required = policy.measurement_allowlist
    if not required:
        # Fail-closed when the allow-list is empty, per chapter 02.
        return CheckResult(
            name="measurement_in_allowlist",
            passed=False,
            field_checked="cpu_report.measurement",
            observed=observed,
            required=required,
            chapter_02_failure_mode=1,
        )
    return CheckResult(
        name="measurement_in_allowlist",
        passed=observed in required,
        field_checked="cpu_report.measurement",
        observed=observed,
        required=required,
        chapter_02_failure_mode=1,
    )


def check_tcb_floor(evidence: dict, policy: AttestationPolicy) -> CheckResult:
    """Chapter 02 Failure 2: reported_tcb >= policy.tcb_floor.
    This is the lever that bounds known side-channel exposure."""
    observed = evidence["cpu_report"].get("reported_tcb")
    passed = isinstance(observed, int) and observed >= policy.tcb_floor
    return CheckResult(
        name="tcb_at_or_above_floor",
        passed=passed,
        field_checked="cpu_report.reported_tcb",
        observed=observed,
        required={"min": policy.tcb_floor},
        chapter_02_failure_mode=2,
    )


def check_debug_off(evidence: dict, policy: AttestationPolicy) -> CheckResult:
    """Chapter 02: 'policy.debug must be 0 - a debug-enabled guest can be
    single-stepped by the hypervisor and is not a real TEE.'"""
    observed = evidence["cpu_report"].get("policy", {}).get("debug")
    if not policy.require_debug_off:
        return CheckResult(
            name="debug_off",
            passed=True,
            field_checked="cpu_report.policy.debug",
            observed=observed,
            required="not_enforced",
            chapter_02_failure_mode=0,
        )
    return CheckResult(
        name="debug_off",
        passed=observed == 0,
        field_checked="cpu_report.policy.debug",
        observed=observed,
        required=0,
        chapter_02_failure_mode=0,
    )


def check_report_data_binding(
    evidence: dict, policy: AttestationPolicy,
) -> CheckResult:
    """Chapter 02 Failure 3: report_data must match
    H(ephemeral_pk_hash || deployment_nonce || gpu_binding)."""
    observed = evidence["cpu_report"].get("report_data")
    gpu_binding_hex = None
    if policy.require_gpu:
        gpu_binding_hex = (
            evidence.get("gpu_report", {}).get("device_identity_hash")
        )
    required = _cpu_binding(
        policy.deployment_nonce,
        policy.expected_ephemeral_pk_hash,
        gpu_binding_hex,
    )
    return CheckResult(
        name="report_data_binding",
        passed=observed == required,
        field_checked="cpu_report.report_data",
        observed=observed,
        required=required,
        chapter_02_failure_mode=3,
    )


def check_gpu_attestation(
    evidence: dict, policy: AttestationPolicy,
) -> CheckResult:
    """Chapter 02 Failure 4 (composed CPU+GPU policy): if the deployment
    has a GPU, the GPU attestation EAT must pass (cc_mode enabled,
    firmware_version >= floor, debug off, device_id in allow-list)."""
    if not policy.require_gpu:
        return CheckResult(
            name="gpu_attestation",
            passed=True,
            field_checked="gpu_report",
            observed=None,
            required="not_required",
            chapter_02_failure_mode=0,
        )
    gpu = evidence.get("gpu_report")
    if not isinstance(gpu, dict):
        return CheckResult(
            name="gpu_attestation",
            passed=False,
            field_checked="gpu_report",
            observed=gpu,
            required={"cc_mode": True,
                      "firmware_version_min": policy.gpu_firmware_floor,
                      "debug": 0},
            chapter_02_failure_mode=4,
        )
    passed = (
        gpu.get("cc_mode") is True
        and isinstance(gpu.get("firmware_version"), int)
        and gpu["firmware_version"] >= policy.gpu_firmware_floor
        and gpu.get("debug") == 0
    )
    return CheckResult(
        name="gpu_attestation",
        passed=passed,
        field_checked="gpu_report",
        observed={k: gpu.get(k) for k in ("cc_mode", "firmware_version", "debug")},
        required={"cc_mode": True,
                  "firmware_version_min": policy.gpu_firmware_floor,
                  "debug": 0},
        chapter_02_failure_mode=4,
    )


ALL_CHECKS = (
    check_measurement,
    check_tcb_floor,
    check_debug_off,
    check_report_data_binding,
    check_gpu_attestation,
)


def verify(evidence: dict, policy: AttestationPolicy) -> list[CheckResult]:
    return [c(evidence, policy) for c in ALL_CHECKS]


def all_passed(results: list[CheckResult]) -> bool:
    return all(r.passed for r in results)


# --- Self-test matrix ------------------------------------------------------


def _tamper(evidence: dict, field_path: str, new_value: object) -> dict:
    """Return a deep copy of evidence with one dotted field replaced."""
    tampered = copy.deepcopy(evidence)
    parts = field_path.split(".")
    cursor = tampered
    for part in parts[:-1]:
        cursor = cursor.setdefault(part, {})
    cursor[parts[-1]] = new_value
    return tampered


def run_self_tests(
    good_evidence: dict, policy: AttestationPolicy,
) -> list[dict]:
    """Chapter 02 acceptance test: for each policy-relevant field, tamper it
    and confirm the verifier rejects. Returns a list of self-test results.

    A passing self-test matrix means every tampered copy is rejected; a
    failing matrix means some tampered copy was accepted, which indicates
    a policy gap.
    """
    tamper_cases = [
        ("cpu_report.measurement",
         "0" * 96,   # a measurement not in the allow-list
         "measurement_in_allowlist"),
        ("cpu_report.reported_tcb",
         max(policy.tcb_floor - 1, 0),
         "tcb_at_or_above_floor"),
        ("cpu_report.policy.debug",
         1,
         "debug_off"),
        ("cpu_report.report_data",
         "ff" * 32,
         "report_data_binding"),
    ]
    if policy.require_gpu:
        tamper_cases.append(
            ("gpu_report.cc_mode", False, "gpu_attestation")
        )
        tamper_cases.append(
            ("gpu_report.firmware_version",
             max(policy.gpu_firmware_floor - 1, 0),
             "gpu_attestation"),
        )
    out = []
    for field_path, new_value, expected_check_to_fail in tamper_cases:
        tampered = _tamper(good_evidence, field_path, new_value)
        results = verify(tampered, policy)
        accepted = all_passed(results)
        failed_check_names = [r.name for r in results if not r.passed]
        out.append({
            "tampered_field": field_path,
            "replaced_with": new_value,
            "expected_check_to_fail": expected_check_to_fail,
            "accepted": accepted,
            "self_test_ok": (not accepted)
                             and (expected_check_to_fail in failed_check_names),
            "actual_failed_checks": failed_check_names,
        })
    return out


# --- Stanza emitter --------------------------------------------------------


def emit_stanza(
    out_dir: Path, run_id: str, policy: AttestationPolicy,
    results: list[CheckResult], self_tests: list[dict],
) -> dict:
    stanza = {
        "run_id": run_id,
        "rats_roles": {
            "attester": "SEV-SNP guest + H100 CC GPU (if require_gpu)",
            "verifier": "this file (policy slice only; signature + chain "
                        "walking in exercise 02 / production verifier)",
            "relying_party": f"KMS shape = {policy.kms_shape}",
            "endorser": "AMD (CPU) + NVIDIA (GPU)",
        },
        "policy_snapshot": {
            "measurement_allowlist": list(policy.measurement_allowlist),
            "tcb_floor": policy.tcb_floor,
            "gpu_firmware_floor": policy.gpu_firmware_floor,
            "require_gpu": policy.require_gpu,
            "require_debug_off": policy.require_debug_off,
            "policy_review_cadence": policy.policy_review_cadence,
            "kms_shape": policy.kms_shape,
        },
        "checks": [
            {
                "name": r.name,
                "passed": r.passed,
                "field_checked": r.field_checked,
                "observed": r.observed,
                "required": (
                    list(r.required) if isinstance(r.required, tuple)
                    else r.required
                ),
                "chapter_02_failure_mode": r.chapter_02_failure_mode,
            }
            for r in results
        ],
        "self_test_matrix": self_tests,
        "gate": {
            "overall_pass": all_passed(results)
                             and all(st["self_test_ok"] for st in self_tests),
            "note": (
                "chapter 02 acceptance test: a correctly-formed report "
                "with one tampered field must be rejected; the self-test "
                "matrix is the CI rendering of that acceptance test"
            ),
        },
        "boundary": {
            "this_file_owns": [
                "policy configuration (measurement allow-list, TCB floor, "
                "GPU firmware floor, report_data binding)",
                "the four chapter-02 policy-check invariants",
                "the self-test matrix (chapter-02 acceptance test as CI)",
            ],
            "exercise_02_owns": [
                "parsing the raw SEV-SNP attestation report",
                "walking the VCEK -> ASK -> ARK certificate chain",
                "verifying the report signature",
            ],
            "ai_infra_security_owns": [
                "fleet-scale attestation operations",
                "VCEK certificate rotation at fleet scale",
                "KMS / HSM integration at platform scale",
                "fleet-wide microcode patching discipline",
            ],
        },
    }
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / "attestation-policy-stanza.json").write_text(
        json.dumps(stanza, indent=2, sort_keys=True) + "\n",
        encoding="utf-8",
    )
    return stanza


# --- CLI -------------------------------------------------------------------


def _load_policy_from_args(args: argparse.Namespace) -> AttestationPolicy:
    if args.policy_json:
        data = json.loads(Path(args.policy_json).read_text())
        return AttestationPolicy(
            measurement_allowlist=tuple(data["measurement_allowlist"]),
            tcb_floor=int(data["tcb_floor"]),
            gpu_firmware_floor=int(data["gpu_firmware_floor"]),
            deployment_nonce=data["deployment_nonce"],
            expected_ephemeral_pk_hash=data["expected_ephemeral_pk_hash"],
            require_gpu=bool(data.get("require_gpu", True)),
            require_debug_off=bool(data.get("require_debug_off", True)),
            policy_review_cadence=data.get(
                "policy_review_cadence", "per_cve_or_quarterly"),
            kms_shape=data.get("kms_shape", "self_hosted"),
        )
    return AttestationPolicy(
        measurement_allowlist=tuple(args.measurement),
        tcb_floor=args.tcb_floor,
        gpu_firmware_floor=args.gpu_firmware_floor,
        deployment_nonce=args.deployment_nonce,
        expected_ephemeral_pk_hash=args.ephemeral_pk_hash,
        require_gpu=args.require_gpu,
        require_debug_off=args.require_debug_off,
        kms_shape=args.kms_shape,
    )


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--run-id", required=True)
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument("--evidence-json", required=True, type=Path)
    ap.add_argument("--policy-json", default=None, type=Path,
                    help="Path to a JSON file holding the full policy.")
    # Inline-policy flags, used when --policy-json is not provided.
    ap.add_argument("--measurement", action="append", default=[],
                    help="A hex measurement in the allow-list (repeatable).")
    ap.add_argument("--tcb-floor", type=int, default=0)
    ap.add_argument("--gpu-firmware-floor", type=int, default=0)
    ap.add_argument("--deployment-nonce", default="")
    ap.add_argument("--ephemeral-pk-hash", default="")
    ap.add_argument("--require-gpu", action="store_true")
    ap.add_argument("--require-debug-off", action="store_true", default=True)
    ap.add_argument("--kms-shape",
                    choices=["aws_nitro", "azure_mhsm_skr", "self_hosted"],
                    default="self_hosted")
    args = ap.parse_args(argv)

    evidence = load_evidence(args.evidence_json)
    policy = _load_policy_from_args(args)
    results = verify(evidence, policy)
    self_tests = run_self_tests(evidence, policy)
    out = args.out_dir / args.run_id
    stanza = emit_stanza(out, args.run_id, policy, results, self_tests)

    print(f"Run: {args.run_id}")
    print(f"Policy: kms_shape={policy.kms_shape}, "
          f"allowlist_size={len(policy.measurement_allowlist)}, "
          f"tcb_floor={policy.tcb_floor}, "
          f"gpu_firmware_floor={policy.gpu_firmware_floor}, "
          f"require_gpu={policy.require_gpu}")
    for r in results:
        verdict = "PASS" if r.passed else "FAIL"
        print(f"  [{verdict}] {r.name}  ({r.field_checked})")
    print("Self-test matrix:")
    for st in self_tests:
        ok = "OK" if st["self_test_ok"] else "GAP"
        print(f"  [{ok}] tamper {st['tampered_field']}  "
              f"-> expected_fail={st['expected_check_to_fail']}, "
              f"accepted={st['accepted']}")
    overall = stanza["gate"]["overall_pass"]
    print(f"Overall: {'PASS' if overall else 'FAIL'}")
    print(f"Artefact: {out / 'attestation-policy-stanza.json'}")
    return 0 if overall else 1


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~320 lines. Read it end-to-end before running — each check is annotated to the chapter-02 failure mode it implements, and the self-test matrix is the chapter-02 acceptance test rendered as CI.

## Step 3 — Build a good-evidence fixture and a matching policy

Write a known-good SEV-SNP + H100 CC evidence fixture, with the `report_data` field computed from the chapter-02 binding function. The CLI will read this plus a matching policy; both need to agree on the binding.

```bash
python3 - <<'PY'
import hashlib, json, pathlib

nonce = "ab" * 16              # 32-byte deployment nonce
pk_hash = "cd" * 32            # 32-byte SHA-256 of the enclave ephemeral pk
gpu_device_hash = "ef" * 32    # 32-byte NVIDIA device identity hash
measurement_ok = "11" * 48     # 48-byte SHA-384 measurement (hex)

h = hashlib.sha256()
h.update(bytes.fromhex(pk_hash))
h.update(bytes.fromhex(nonce))
h.update(bytes.fromhex(gpu_device_hash))
report_data = h.hexdigest()

evidence = {
    "cpu_report": {
        "measurement": measurement_ok,
        "reported_tcb": 42,
        "policy": {"debug": 0, "smt": 0, "migrate_ma": 0},
        "report_data": report_data,
        "chip_id": "00" * 64,
    },
    "gpu_report": {
        "device_identity_hash": gpu_device_hash,
        "cc_mode": True,
        "firmware_version": 7,
        "debug": 0,
    },
}
pathlib.Path("fixtures").mkdir(exist_ok=True)
pathlib.Path("fixtures/evidence-good.json").write_text(json.dumps(evidence, indent=2))

policy = {
    "measurement_allowlist": [measurement_ok],
    "tcb_floor": 40,
    "gpu_firmware_floor": 5,
    "deployment_nonce": nonce,
    "expected_ephemeral_pk_hash": pk_hash,
    "require_gpu": True,
    "require_debug_off": True,
    "kms_shape": "azure_mhsm_skr",
    "policy_review_cadence": "per_cve_or_quarterly",
}
pathlib.Path("fixtures/policy-good.json").write_text(json.dumps(policy, indent=2))
print("wrote fixtures/evidence-good.json and fixtures/policy-good.json")
PY
```

**Expected:** `wrote fixtures/evidence-good.json and fixtures/policy-good.json`.

## Step 4 — Run against the good evidence

```bash
python3 attestation_policy.py \
  --run-id cpu-gpu-good \
  --evidence-json fixtures/evidence-good.json \
  --policy-json fixtures/policy-good.json
```

**Expected:**

```
Run: cpu-gpu-good
Policy: kms_shape=azure_mhsm_skr, allowlist_size=1, tcb_floor=40, gpu_firmware_floor=5, require_gpu=True
  [PASS] measurement_in_allowlist  (cpu_report.measurement)
  [PASS] tcb_at_or_above_floor     (cpu_report.reported_tcb)
  [PASS] debug_off                 (cpu_report.policy.debug)
  [PASS] report_data_binding       (cpu_report.report_data)
  [PASS] gpu_attestation           (gpu_report)
Self-test matrix:
  [OK] tamper cpu_report.measurement           -> expected_fail=measurement_in_allowlist, accepted=False
  [OK] tamper cpu_report.reported_tcb          -> expected_fail=tcb_at_or_above_floor,    accepted=False
  [OK] tamper cpu_report.policy.debug          -> expected_fail=debug_off,                accepted=False
  [OK] tamper cpu_report.report_data           -> expected_fail=report_data_binding,      accepted=False
  [OK] tamper gpu_report.cc_mode               -> expected_fail=gpu_attestation,          accepted=False
  [OK] tamper gpu_report.firmware_version      -> expected_fail=gpu_attestation,          accepted=False
Overall: PASS
Artefact: artefacts/cpu-gpu-good/attestation-policy-stanza.json
```

Open `artefacts/cpu-gpu-good/attestation-policy-stanza.json`. Three things to check:

- **`rats_roles` names each of RFC 9334's four roles** (attester, verifier, relying party, endorser). Chapter 02 says: "Use these names in your design docs; they are what a careful reviewer will match against." The stanza is the RATS-vocabulary artefact.
- **`checks[*].chapter_02_failure_mode`** labels each check with the failure-mode number it guards. A review that goes line-by-line should be able to point to chapter 02 section numbers for failure modes 1, 2, 3, and 4.
- **`self_test_matrix[*].self_test_ok`** is `true` for every row. The chapter-02 acceptance test is: "given a correctly-formed attestation report with one tampered field, the verifier rejects it". This matrix is that test as CI — each row is one tampered copy, each row's `self_test_ok` means the verifier correctly rejected it.
- **`boundary.ai_infra_security_owns`** keeps the chapter-02 (and chapter-08) cross-reference visible. This lab's slice is the policy configuration; fleet-scale attestation operations, VCEK certificate rotation, and microcode patching belong to the sibling role at level 35.

## Step 5 — Watch the gate fire on a policy with a missing allow-list

Simulate chapter 02's named Failure 1 (policy missing a measurement check) by shipping an empty allow-list:

```bash
python3 - <<'PY'
import json, pathlib
# Keep the good binding; empty the allow-list.
p = json.loads(pathlib.Path("fixtures/policy-good.json").read_text())
p["measurement_allowlist"] = []
pathlib.Path("fixtures/policy-missing-allowlist.json").write_text(json.dumps(p, indent=2))
PY

python3 attestation_policy.py \
  --run-id policy-empty-allowlist \
  --evidence-json fixtures/evidence-good.json \
  --policy-json fixtures/policy-missing-allowlist.json
```

**Expected:**

```
  [FAIL] measurement_in_allowlist  (cpu_report.measurement)
  ...
Overall: FAIL
```

Exit code 1. The chapter-02 "fail closed when the policy file is empty" invariant is wired through — a policy that ships with no measurements enumerated does not degrade silently into "accept any measurement".

## Step 6 — Watch the self-test catch a GPU-binding gap

Suppose the engineer softens the CPU report-data binding by removing the GPU identity from it (so CPU attestation can be reused across hosts). This is the chapter-02 "replay-pairing attack" surface. Simulate by regenerating the CPU `report_data` with no GPU binding mixed in:

```bash
python3 - <<'PY'
import hashlib, json, pathlib
ev = json.loads(pathlib.Path("fixtures/evidence-good.json").read_text())
nonce = "ab" * 16
pk_hash = "cd" * 32
# The CPU attestation was issued without binding the GPU identity.
h = hashlib.sha256()
h.update(bytes.fromhex(pk_hash))
h.update(bytes.fromhex(nonce))
# No GPU binding!
ev["cpu_report"]["report_data"] = h.hexdigest()
pathlib.Path("fixtures/evidence-unbound-gpu.json").write_text(json.dumps(ev, indent=2))
PY

python3 attestation_policy.py \
  --run-id cpu-gpu-unbound \
  --evidence-json fixtures/evidence-unbound-gpu.json \
  --policy-json fixtures/policy-good.json
```

**Expected:** `[FAIL] report_data_binding`, overall `FAIL`, exit code 1. The chapter-02 third policy failure mode (missing `report_data` binding) is caught, because the policy expects the binding to include the GPU identity but the CPU report was computed without it. This is the "often the most-missed check in a hastily-built policy" — chapter 02's words — rendered as a CI gate.

## Step 7 — Write the test suite

Open `test_attestation_policy.py` and paste:

```python
"""Tests for the attestation-policy verifier and the self-test matrix.

Correctness strategy:
  - Exercise each of the four chapter-02 policy checks on positive and
    negative evidence.
  - Confirm the self-test matrix catches every tamper.
  - Confirm the CLI exit code is 0 only when both the real evidence and
    every tampered copy produce the expected verdict.
"""
import copy
import hashlib
import json
from pathlib import Path

import pytest

from attestation_policy import (
    AttestationPolicy,
    all_passed,
    check_debug_off,
    check_gpu_attestation,
    check_measurement,
    check_report_data_binding,
    check_tcb_floor,
    main,
    run_self_tests,
    verify,
)


# --- Fixtures --------------------------------------------------------------


NONCE = "ab" * 16
PK_HASH = "cd" * 32
GPU_HASH = "ef" * 32
MEASUREMENT = "11" * 48


def _binding(nonce: str, pk_hash: str, gpu_hash: str | None) -> str:
    h = hashlib.sha256()
    h.update(bytes.fromhex(pk_hash))
    h.update(bytes.fromhex(nonce))
    if gpu_hash:
        h.update(bytes.fromhex(gpu_hash))
    return h.hexdigest()


@pytest.fixture
def good_evidence() -> dict:
    return {
        "cpu_report": {
            "measurement": MEASUREMENT,
            "reported_tcb": 42,
            "policy": {"debug": 0, "smt": 0, "migrate_ma": 0},
            "report_data": _binding(NONCE, PK_HASH, GPU_HASH),
            "chip_id": "00" * 64,
        },
        "gpu_report": {
            "device_identity_hash": GPU_HASH,
            "cc_mode": True,
            "firmware_version": 7,
            "debug": 0,
        },
    }


@pytest.fixture
def good_policy() -> AttestationPolicy:
    return AttestationPolicy(
        measurement_allowlist=(MEASUREMENT,),
        tcb_floor=40,
        gpu_firmware_floor=5,
        deployment_nonce=NONCE,
        expected_ephemeral_pk_hash=PK_HASH,
        require_gpu=True,
        require_debug_off=True,
        kms_shape="azure_mhsm_skr",
    )


# --- Per-check tests --------------------------------------------------------


def test_measurement_in_allowlist_passes(good_evidence, good_policy):
    assert check_measurement(good_evidence, good_policy).passed


def test_measurement_fails_closed_on_empty_allowlist(good_evidence, good_policy):
    """Chapter 02 Failure 1: the fix is fail-closed on empty allow-list."""
    policy = AttestationPolicy(
        measurement_allowlist=(),
        tcb_floor=good_policy.tcb_floor,
        gpu_firmware_floor=good_policy.gpu_firmware_floor,
        deployment_nonce=good_policy.deployment_nonce,
        expected_ephemeral_pk_hash=good_policy.expected_ephemeral_pk_hash,
    )
    assert check_measurement(good_evidence, policy).passed is False


def test_measurement_fails_on_substituted_image(good_evidence, good_policy):
    tampered = copy.deepcopy(good_evidence)
    tampered["cpu_report"]["measurement"] = "22" * 48
    assert check_measurement(tampered, good_policy).passed is False


def test_tcb_floor_rejects_unpatched_cpu(good_evidence, good_policy):
    tampered = copy.deepcopy(good_evidence)
    tampered["cpu_report"]["reported_tcb"] = 39  # below floor of 40
    assert check_tcb_floor(tampered, good_policy).passed is False


def test_debug_on_is_rejected(good_evidence, good_policy):
    tampered = copy.deepcopy(good_evidence)
    tampered["cpu_report"]["policy"]["debug"] = 1
    assert check_debug_off(tampered, good_policy).passed is False


def test_report_data_binding_requires_gpu_identity(good_evidence, good_policy):
    """Chapter 02 Failure 3: the binding must include the GPU identity so
    an attacker cannot pair a legitimate CPU report with a different GPU."""
    tampered = copy.deepcopy(good_evidence)
    tampered["cpu_report"]["report_data"] = _binding(
        NONCE, PK_HASH, None)  # GPU identity NOT mixed in
    assert check_report_data_binding(tampered, good_policy).passed is False


def test_gpu_cc_mode_off_is_rejected(good_evidence, good_policy):
    tampered = copy.deepcopy(good_evidence)
    tampered["gpu_report"]["cc_mode"] = False
    assert check_gpu_attestation(tampered, good_policy).passed is False


def test_gpu_firmware_floor_rejects_old_firmware(good_evidence, good_policy):
    tampered = copy.deepcopy(good_evidence)
    tampered["gpu_report"]["firmware_version"] = 4
    assert check_gpu_attestation(tampered, good_policy).passed is False


# --- Full verify + self-test -----------------------------------------------


def test_verify_passes_on_good_evidence(good_evidence, good_policy):
    assert all_passed(verify(good_evidence, good_policy))


def test_self_test_matrix_catches_every_tamper(good_evidence, good_policy):
    """Chapter 02 acceptance test: every tampered copy must be rejected."""
    matrix = run_self_tests(good_evidence, good_policy)
    assert len(matrix) >= 4, "expected at least one row per chapter-02 failure mode"
    for row in matrix:
        assert row["self_test_ok"], (
            f"self-test gap on tamper of {row['tampered_field']}: "
            f"accepted={row['accepted']}, "
            f"failed_checks={row['actual_failed_checks']}"
        )


# --- CLI contract -----------------------------------------------------------


def _write_fixtures(tmp_path: Path) -> tuple[Path, Path]:
    evidence = {
        "cpu_report": {
            "measurement": MEASUREMENT,
            "reported_tcb": 42,
            "policy": {"debug": 0, "smt": 0, "migrate_ma": 0},
            "report_data": _binding(NONCE, PK_HASH, GPU_HASH),
            "chip_id": "00" * 64,
        },
        "gpu_report": {
            "device_identity_hash": GPU_HASH,
            "cc_mode": True,
            "firmware_version": 7,
            "debug": 0,
        },
    }
    policy = {
        "measurement_allowlist": [MEASUREMENT],
        "tcb_floor": 40,
        "gpu_firmware_floor": 5,
        "deployment_nonce": NONCE,
        "expected_ephemeral_pk_hash": PK_HASH,
        "require_gpu": True,
        "require_debug_off": True,
        "kms_shape": "self_hosted",
    }
    ev = tmp_path / "evidence.json"
    pol = tmp_path / "policy.json"
    ev.write_text(json.dumps(evidence))
    pol.write_text(json.dumps(policy))
    return ev, pol


def test_cli_pass_exits_zero(tmp_path):
    ev, pol = _write_fixtures(tmp_path)
    rc = main([
        "--run-id", "test-pass",
        "--out-dir", str(tmp_path),
        "--evidence-json", str(ev),
        "--policy-json", str(pol),
    ])
    assert rc == 0
    stanza = json.loads(
        (tmp_path / "test-pass" / "attestation-policy-stanza.json").read_text()
    )
    for key in ("rats_roles", "policy_snapshot", "checks",
                "self_test_matrix", "gate", "boundary"):
        assert key in stanza, f"missing stanza field {key}"
    assert stanza["gate"]["overall_pass"] is True
    # Chapter 02 RATS roles present
    for role in ("attester", "verifier", "relying_party", "endorser"):
        assert role in stanza["rats_roles"]


def test_cli_fail_on_empty_allowlist_exits_one(tmp_path):
    ev, pol = _write_fixtures(tmp_path)
    pol_data = json.loads(pol.read_text())
    pol_data["measurement_allowlist"] = []
    pol.write_text(json.dumps(pol_data))
    rc = main([
        "--run-id", "test-fail",
        "--out-dir", str(tmp_path),
        "--evidence-json", str(ev),
        "--policy-json", str(pol),
    ])
    assert rc == 1
```

Run it:

```bash
pytest -q test_attestation_policy.py
```

**Expected:** all tests green in under five seconds.

## Step 8 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the deployment you will defend.

- **Add a VMPL check.** Chapter 02 names `vmpl` as a release-policy field ("must be the expected privilege level — guards against a report issued from a less-privileged VMPL being accepted for a higher-trust context"). Extend the policy with `expected_vmpl` and add `check_vmpl` to `ALL_CHECKS`; tamper a VMPL mismatch in the self-test matrix. Source: chapter 02 step 4 (verifier applies policy).
- **Add an EAT freshness window.** Chapter 02 names `nbf <= now <= nbf + 5 minutes` as the freshness bound in the KMS policy. Add a `max_evidence_age_seconds` field to the policy and an `issued_at` field to the evidence; the verifier rejects stale evidence. Self-test row: tamper `issued_at` to be older than the window. Source: chapter 02 KMS-policy worked example.
- **Add a KMS-shape-specific stanza sub-block.** When `kms_shape == "aws_nitro"`, emit a `kms_policy` sub-block with the AWS chapter-03 Shape A JSON structure (`kms:RecipientAttestation:ImageSha384`, etc.); when `azure_mhsm_skr`, emit the chapter-03 Shape B JSON. The stanza is then one copy-paste away from the KMS it will be enforced on. Source: chapter 03 "KMS-held session keys — the policy is the control" section.
- **Add a measurement-rotation audit trail.** When the allow-list has more than one measurement, require each measurement to come with a `{digest, reviewed_by, reviewed_at, image_version}` dict in a sidecar file; the verifier fails if the audit trail is missing. Source: chapter 02 lifecycle discipline — "the allow-list is the artefact you sign off".

Re-run `pytest -q test_attestation_policy.py` after adding the extension; confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 attestation_policy.py --run-id cpu-gpu-good --evidence-json fixtures/evidence-good.json --policy-json fixtures/policy-good.json` emits `artefacts/cpu-gpu-good/attestation-policy-stanza.json` with `gate.overall_pass == true` and exit code 0.
- [ ] Step-5 (empty allow-list) and Step-6 (unbound CPU↔GPU `report_data`) both exit with code 1 and the stanza's gate reflects the failure — chapter-02 Failure 1 and Failure 3 caught as CI gates.
- [ ] The Step-4 stanza has `self_test_matrix[*].self_test_ok == true` for every row — the chapter-02 acceptance test ("given a correctly-formed report with one tampered field, the verifier rejects it") is wired through.
- [ ] `pytest -q test_attestation_policy.py` is green, including the Step-8 extension's test.
- [ ] You can state, without rereading chapter 02, (a) why the policy must fail-closed on an empty allow-list (chapter-02 Failure 1: "accept any measurement signed by the right chip" is not enough), (b) why `report_data` must bind both the ephemeral public key and the GPU identity when the deployment has a GPU (chapter-02 composed CPU+GPU policy: without the binding, an attacker can race a CPU attestation from one host with a stolen session request bound to a different GPU — the "replay-pairing attack"), and (c) why the self-test matrix is a release-gate artefact and not just a unit-test formality (chapter-02 acceptance test is the chapter's named rejection criterion for a policy).

Keep the folder — this harness is the attestation-policy half of the chapter-02 release package. It pairs with lab 02's PCC rubric scorer and lab 03's memo linter. The DPIA (mod-111) will quote the `policy_snapshot` and `self_test_matrix` when an auditor asks how the KMS release policy is proven to catch the chapter-02 named failure modes.
