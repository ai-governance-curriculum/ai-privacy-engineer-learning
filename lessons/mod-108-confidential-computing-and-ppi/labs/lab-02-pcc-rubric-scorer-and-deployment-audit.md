# Lab 02 — Apple-PCC-Five-Property Rubric Scorer and Deployment Audit Emitter

**Duration:** ~60 minutes · **Primary chapter:** 04 (secondary: 01, 02, 07) · **Output:** a runnable Python CLI + a committed pytest suite + a chapter-04-shaped one-page PCC audit for one pinned deployment manifest

## Objective

Chapter 04 teaches Apple PCC's five published core properties — stateless computation on personal data, enforceable guarantees, no privileged runtime access, non-targetability, and verifiable transparency — and the "design-review template" one-pager that scores a deployment against each property as `Full / Partial / None`. The chapter also names the "gap most deployments have" against each property: default telemetry pipelines breaking statelessness; procedural ("the security team will audit") instead of platform-enforced guarantees; break-glass SSH paths breaking no-privileged-access; session stickiness or VIP routing breaking non-targetability; absent deterministic build or image-transparency breaking verifiable transparency. Chapter 04's final table ("Translating each PCC property into your deployment's requirements") is the per-property checklist your audit cites.

This lab builds the privacy-engineer-side artefact chapter 04 assumes on the output side: a CLI that consumes a deployment manifest YAML/JSON (what the deployment logs, which admin services are enabled, how routing picks nodes, whether the image build is deterministic, where the transparency log lives) and emits:

- A **per-property score** — `Full / Partial / None` with the mechanism, the compliance evidence, and the gaps.
- A **one-page audit** in the chapter-04 "design-review template" shape, ready to attach to a DPIA or paste into a PR.
- A **compliance headline** — the ticked-column count that chapter 04 names as the PCC-quality indicator ("five columns = PCC quality, three columns = defensible claim, fewer than three = marketing claim").
- A **merge-blocker exit code** if the compliance headline falls below a configurable gate (default: 3 columns, i.e., "defensible claim" floor), with a non-zero exit also when any specific property is tagged `None`.

This lab is **not** a replacement for exercise 04 (which is a structured read of Apple's published PCC Security Guide and the Virtual Research Environment, applied to a specific deployment's design doc). Exercise 04 is the design-doc review as an exercise in close reading; this lab is the manifest-driven rubric scorer that produces the CI artefact and the committed audit. The two are complementary: exercise 04 interrogates the design in prose; this lab enforces the rubric on a manifest the design doc links to.

The manifest is a *declaration*: the person authoring it states what the deployment does. Nothing in this lab inspects the deployment live — the manifest is the ground truth and the engineer who authors it carries the burden of making it accurate. The audit is only as good as the manifest; chapter 04's "verifiable transparency" property is the explicit meta-check that the manifest itself is verifiable.

## Prerequisites

- Chapter 01 (trust model) and chapter 02 (attestation / KMS policy) read for context.
- Chapter 04 (Apple PCC blueprint, the five properties, the gap for each, the design-review template) read closely.
- Chapter 07 (confidential-AI memo) read for the downstream artefact this audit feeds.
- Python 3.10+ and `pytest`:

  ```bash
  pip install 'pytest>=7.0'
  ```

- A scratch folder you can commit into or throw away — this lab writes about ~280 lines of Python plus one JSON fixture.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-pcc-rubric/{artefacts,fixtures} && cd lab02-pcc-rubric
touch pcc_rubric.py test_pcc_rubric.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `pcc_rubric.py`, `test_pcc_rubric.py`.

## Step 2 — Author the scorer

Open `pcc_rubric.py`. The file has five sections: the manifest schema, the five per-property scorers, the compliance aggregator, the audit emitter, and the CLI. Paste:

```python
"""Apple-PCC-five-property rubric scorer for a confidential-AI deployment.

Consumes a deployment manifest (declaration of what the deployment logs,
which admin services are enabled, how routing picks nodes, whether the
image build is deterministic, etc.), scores against chapter 04's five
properties, and emits the one-page audit.

Chapter 04's final table:
  Stateless computation         - immutable root FS; aggregated telemetry
                                  only; memory sanitisation; no cross-
                                  request caching.
  Enforceable guarantees        - KMS-gated session keys; measurement
                                  allow-list; signed policy; no break-glass.
  No privileged runtime access  - no SSH / shell / debug port; serial
                                  console off; drain-and-attach forensics.
  Non-targetability             - identity-blind routing; no session
                                  stickiness; large homogeneous fleet.
  Verifiable transparency       - deterministic build; publicly
                                  inspectable image; transparency log;
                                  attestation-to-log binding; third-party
                                  research program.

Chapter 04 compliance headline:
  5 columns ticked -> 'PCC quality'
  3-4 columns      -> 'defensible privacy claim for most enterprise buyers'
  <3 columns       -> 'marketing claim, not an engineering one'

This file renders chapter 04's design-review template as a CI artefact.
"""
from __future__ import annotations

import argparse
import json
import sys
from dataclasses import asdict, dataclass, field
from pathlib import Path


# --- Manifest + score dataclasses ------------------------------------------


@dataclass
class DeploymentManifest:
    """A declaration of what the deployment does on each PCC axis.

    Stateless computation on personal data:
      has_immutable_root_fs: bool
      prompt_write_paths: list[str]  -- ANY entry here is a trust boundary
      telemetry_schema: str          -- 'aggregate_only' | 'per_request' |
                                      'raw_prompt'
      cross_request_kv_cache: bool
      session_key_destroyed_at_end: bool

    Enforceable guarantees:
      kms_gates_session_key_on_attestation: bool
      measurement_allowlist_pinned: bool
      policy_version_controlled_and_signed: bool
      break_glass_decryption_path_exists: bool
      trust_chain_enumerable: bool

    No privileged runtime access:
      ssh_or_kubectl_exec_enabled_on_prod_enclave: bool
      serial_console_enabled: bool
      debug_flag_runtime_flippable: bool
      forensics_model: str  -- 'drain_and_attach' | 'live_attach'

    Non-targetability:
      client_identity_terminated_before_enclave: bool
      routing_is_identity_blind: bool
      session_stickiness: bool
      vip_or_dedicated_pool: bool
      fleet_size: int

    Verifiable transparency:
      deterministic_build: bool
      image_publicly_inspectable: bool
      transparency_log_url: str      -- empty string if none
      attestation_binds_to_log_entry: bool
      third_party_research_program: bool

    Deployment metadata:
      deployment_name: str
      deployment_has_gpu: bool
      note: str                       -- free-text for stakeholder context
    """
    # Stateless
    has_immutable_root_fs: bool = False
    prompt_write_paths: tuple[str, ...] = ()
    telemetry_schema: str = "per_request"
    cross_request_kv_cache: bool = False
    session_key_destroyed_at_end: bool = False
    # Enforceable
    kms_gates_session_key_on_attestation: bool = False
    measurement_allowlist_pinned: bool = False
    policy_version_controlled_and_signed: bool = False
    break_glass_decryption_path_exists: bool = True
    trust_chain_enumerable: bool = False
    # No privileged runtime access
    ssh_or_kubectl_exec_enabled_on_prod_enclave: bool = True
    serial_console_enabled: bool = True
    debug_flag_runtime_flippable: bool = True
    forensics_model: str = "live_attach"
    # Non-targetability
    client_identity_terminated_before_enclave: bool = False
    routing_is_identity_blind: bool = False
    session_stickiness: bool = True
    vip_or_dedicated_pool: bool = False
    fleet_size: int = 1
    # Verifiable transparency
    deterministic_build: bool = False
    image_publicly_inspectable: bool = False
    transparency_log_url: str = ""
    attestation_binds_to_log_entry: bool = False
    third_party_research_program: bool = False
    # Metadata
    deployment_name: str = "unknown"
    deployment_has_gpu: bool = True
    note: str = ""


@dataclass
class PropertyScore:
    name: str
    compliance: str              # 'Full' | 'Partial' | 'None'
    mechanism: str
    gaps: list[str] = field(default_factory=list)
    risk_if_not_held: str = ""


# --- Per-property scorers --------------------------------------------------


def score_stateless(m: DeploymentManifest) -> PropertyScore:
    gaps: list[str] = []
    if not m.has_immutable_root_fs:
        gaps.append(
            "root filesystem is writable; chapter 04 requires an immutable "
            "signed read-only image")
    if m.prompt_write_paths:
        gaps.append(
            f"prompt-tainted write paths: {sorted(m.prompt_write_paths)} - "
            "chapter 04: 'list every write path from the enclave to any "
            "persistent store or any external service'")
    if m.telemetry_schema != "aggregate_only":
        gaps.append(
            f"telemetry_schema={m.telemetry_schema!r}; chapter 04 permits "
            "only aggregate-only telemetry; per-request or raw-prompt "
            "telemetry breaks the stateless property")
    if m.cross_request_kv_cache:
        gaps.append(
            "cross-request KV caching enabled; chapter 04 names this "
            "verbatim as a stateless-property failure (one user's cached "
            "state becomes available to another via timing side channels)")
    if not m.session_key_destroyed_at_end:
        gaps.append(
            "session key not destroyed at request end; chapter 04 requires "
            "short-lived session keys with immediate destruction")
    compliance = "Full" if not gaps else ("Partial" if len(gaps) <= 2 else "None")
    mechanism = (
        "immutable root FS, aggregate-only telemetry, session-scoped "
        "memory, no cross-request state"
    )
    return PropertyScore(
        name="stateless_computation_on_personal_data",
        compliance=compliance,
        mechanism=mechanism,
        gaps=gaps,
        risk_if_not_held=(
            "a compromised node later yields a historical corpus of "
            "user prompts and model responses that the stateless "
            "property would otherwise prevent from existing"
        ),
    )


def score_enforceable(m: DeploymentManifest) -> PropertyScore:
    gaps: list[str] = []
    if not m.kms_gates_session_key_on_attestation:
        gaps.append(
            "KMS releases session keys without checking attestation; "
            "chapter 04 names KMS-gated release as the enforcement point")
    if not m.measurement_allowlist_pinned:
        gaps.append(
            "no pinned measurement allow-list; chapter 02's Failure 1 "
            "chains into chapter 04's Property 2 gap")
    if not m.policy_version_controlled_and_signed:
        gaps.append(
            "attestation policy not version-controlled and signed; "
            "chapter 04: 'policy-is-code and policy-is-signed'")
    if m.break_glass_decryption_path_exists:
        gaps.append(
            "break-glass decryption path exists; chapter 04: 'no "
            "human-privileged escape hatch ... the deployment has no "
            '"break-glass" admin path that lets a human decrypt a '
            "request outside the attestation chain'")
    if not m.trust_chain_enumerable:
        gaps.append(
            "trust chain not reducible to an enumerated signature set; "
            "chapter 04: 'trust is reducible to a small, auditable set "
            "of signatures'")
    compliance = "Full" if not gaps else ("Partial" if len(gaps) <= 2 else "None")
    return PropertyScore(
        name="enforceable_guarantees",
        compliance=compliance,
        mechanism=(
            "KMS-gated session-key release; signed attestation policy; "
            "no break-glass path; enumerated trust roots"
        ),
        gaps=gaps,
        risk_if_not_held=(
            "privacy becomes a procedural claim ('the ops team is "
            "trusted not to peek'); the control is not enforceable by "
            "the platform"
        ),
    )


def score_no_privileged_access(m: DeploymentManifest) -> PropertyScore:
    gaps: list[str] = []
    if m.ssh_or_kubectl_exec_enabled_on_prod_enclave:
        gaps.append(
            "SSH / kubectl-exec enabled on production enclave; chapter 04 "
            "names this as the archetypal gap")
    if m.serial_console_enabled:
        gaps.append(
            "serial console enabled; chapter 04: 'the hypervisor-level "
            "serial-console path ... is not available on confidential VMs'")
    if m.debug_flag_runtime_flippable:
        gaps.append(
            "debug flag is runtime-flippable; chapter 04: 'no path to "
            "turn on a debug firehose on a production node'")
    if m.forensics_model != "drain_and_attach":
        gaps.append(
            f"forensics model = {m.forensics_model!r}; chapter 04 "
            "requires drain-and-attach (remove from serving pool, drain "
            "in-flight sessions, wipe memory, then attach with a "
            "different image whose launch measurement re-attests)")
    compliance = "Full" if not gaps else ("Partial" if len(gaps) <= 1 else "None")
    return PropertyScore(
        name="no_privileged_runtime_access",
        compliance=compliance,
        mechanism=(
            "no SSH / shell / debug port on prod enclaves; serial "
            "console off; debug flag build-time only; drain-and-attach "
            "forensics"
        ),
        gaps=gaps,
        risk_if_not_held=(
            "a 3 AM incident-response engineer with a shell on the "
            "enclave sees live prompts and responses; the TEE's "
            "confidentiality guarantee is bypassed by legitimate "
            "operator action"
        ),
    )


def score_non_targetability(m: DeploymentManifest) -> PropertyScore:
    gaps: list[str] = []
    if not m.client_identity_terminated_before_enclave:
        gaps.append(
            "client identity is not terminated before the enclave; "
            "chapter 04: 'client identity is terminated before the enclave'")
    if not m.routing_is_identity_blind:
        gaps.append(
            "routing is not identity-blind; chapter 04: 'load-balancing "
            "is round-robin or based on load, not on user ID, device ID, "
            "or request contents'")
    if m.session_stickiness:
        gaps.append(
            "session stickiness enabled; chapter 04 names 'session "
            "stickiness for cache efficiency' as a non-targetability "
            "failure")
    if m.vip_or_dedicated_pool:
        gaps.append(
            "VIP / dedicated-pool routing enabled; chapter 04: 'No "
            "\"VIP\" routing. Routing a \"high-value customer\" to a "
            "dedicated pool is a targetability vector by construction.'")
    if m.fleet_size < 10:
        gaps.append(
            f"fleet size {m.fleet_size} is small; chapter 04: 'a "
            "smaller fleet with distinguishable nodes is more "
            "vulnerable to targeting than a larger fleet'")
    compliance = "Full" if not gaps else ("Partial" if len(gaps) <= 2 else "None")
    return PropertyScore(
        name="non_targetability",
        compliance=compliance,
        mechanism=(
            "identity terminated before enclave; identity-blind "
            "routing; no session stickiness; no VIP pools; large "
            "homogeneous fleet"
        ),
        gaps=gaps,
        risk_if_not_held=(
            "an attacker who compromises one node and knows a target "
            "user's identity can route that user's traffic to the "
            "compromised node"
        ),
    )


def score_verifiable_transparency(m: DeploymentManifest) -> PropertyScore:
    gaps: list[str] = []
    if not m.deterministic_build:
        gaps.append(
            "build is not deterministic; chapter 04: 'without this, "
            "reproducibility by a third party is empty'")
    if not m.image_publicly_inspectable:
        gaps.append(
            "image not publicly inspectable; chapter 04 requires enough "
            "of the software to be inspectable for a third-party audit")
    if not m.transparency_log_url:
        gaps.append(
            "no transparency log URL; chapter 04 requires an append-only "
            "log the image versions are committed to (CT-style)")
    if not m.attestation_binds_to_log_entry:
        gaps.append(
            "attestation does not bind to a log entry; chapter 04: 'a "
            "deployment that attests to an image not in the log is "
            "invalid'")
    if not m.third_party_research_program:
        gaps.append(
            "no third-party research / bug-bounty program; chapter 04: "
            "'a researcher-incentive program encouraging third-party "
            "inspection'")
    compliance = "Full" if not gaps else ("Partial" if len(gaps) <= 2 else "None")
    return PropertyScore(
        name="verifiable_transparency",
        compliance=compliance,
        mechanism=(
            "deterministic build; publicly inspectable image; "
            "append-only transparency log; attestation-to-log binding; "
            "third-party research program"
        ),
        gaps=gaps,
        risk_if_not_held=(
            "'the security team reviewed the image' is the only "
            "available claim; no external verifiability; chapter 04 "
            "calls this the most-commonly-failing property"
        ),
    )


# --- Aggregator ------------------------------------------------------------


ALL_SCORERS = (
    score_stateless,
    score_enforceable,
    score_no_privileged_access,
    score_non_targetability,
    score_verifiable_transparency,
)


def score_manifest(m: DeploymentManifest) -> list[PropertyScore]:
    return [s(m) for s in ALL_SCORERS]


def compliance_headline(scores: list[PropertyScore]) -> dict:
    """Chapter 04: 5 full = PCC quality; 3-4 full = defensible; <3 = marketing."""
    full = sum(1 for s in scores if s.compliance == "Full")
    partial = sum(1 for s in scores if s.compliance == "Partial")
    none_count = sum(1 for s in scores if s.compliance == "None")
    if full == 5:
        tier = "pcc_quality"
    elif full >= 3:
        tier = "defensible_privacy_claim"
    else:
        tier = "marketing_claim_not_engineering"
    return {
        "full_count": full,
        "partial_count": partial,
        "none_count": none_count,
        "tier": tier,
    }


# --- Audit emitter ---------------------------------------------------------


def emit_audit(
    out_dir: Path, run_id: str, manifest: DeploymentManifest,
    scores: list[PropertyScore], gate_floor_full: int,
) -> dict:
    headline = compliance_headline(scores)
    audit = {
        "run_id": run_id,
        "deployment": {
            "name": manifest.deployment_name,
            "has_gpu": manifest.deployment_has_gpu,
            "note": manifest.note,
        },
        "properties": [
            {
                "name": s.name,
                "compliance": s.compliance,
                "mechanism": s.mechanism,
                "gaps": s.gaps,
                "risk_if_not_held": s.risk_if_not_held,
            }
            for s in scores
        ],
        "headline": headline,
        "gate": {
            "floor_full": gate_floor_full,
            "verdict": (
                "pass" if (headline["full_count"] >= gate_floor_full
                           and headline["none_count"] == 0)
                else "fail"
            ),
            "note": (
                "chapter 04's compliance tiers: 5 Full = pcc_quality, "
                "3-4 = defensible, <3 = marketing claim; a gate of "
                "floor_full=3 enforces the 'defensible privacy claim' "
                "minimum, and any property tagged 'None' is a hard fail"
            ),
        },
        "memo_handoff": {
            "feeds_chapter_07_memo_section": "Section 6 - Boundary to the "
            "other privacy / security controls, plus Section 3 - What "
            "residual trust remains (the gap list rolls up)",
            "chapter_07_failure_mode_prevented":
                "Failure 4 - 'This covers everything': the per-property "
                "compliance tag and gap list keep the memo honest about "
                "what is held and what is not",
        },
    }
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / "pcc-audit.json").write_text(
        json.dumps(audit, indent=2, sort_keys=True) + "\n",
        encoding="utf-8",
    )
    (out_dir / "pcc-audit.md").write_text(
        _render_markdown(audit), encoding="utf-8",
    )
    return audit


def _render_markdown(audit: dict) -> str:
    """Render the chapter-04 design-review-template one-pager."""
    lines = [
        f"# PCC Rubric Audit - {audit['deployment']['name']}",
        "",
        f"Run: `{audit['run_id']}`",
        f"GPU in deployment: `{audit['deployment']['has_gpu']}`",
        f"Headline: **{audit['headline']['tier']}** "
        f"({audit['headline']['full_count']}/5 Full, "
        f"{audit['headline']['partial_count']}/5 Partial, "
        f"{audit['headline']['none_count']}/5 None)",
        f"Gate verdict: **{audit['gate']['verdict'].upper()}** "
        f"(floor_full={audit['gate']['floor_full']})",
        "",
    ]
    for p in audit["properties"]:
        lines.append(f"## {p['name']}")
        lines.append(f"- Compliance: **{p['compliance']}**")
        lines.append(f"- Mechanism: {p['mechanism']}")
        if p["gaps"]:
            lines.append("- Gaps:")
            for g in p["gaps"]:
                lines.append(f"  - {g}")
        else:
            lines.append("- Gaps: none")
        lines.append(f"- Risk if not held: {p['risk_if_not_held']}")
        lines.append("")
    lines.append("## Handoff")
    lines.append(
        f"- Chapter 07 memo section: "
        f"{audit['memo_handoff']['feeds_chapter_07_memo_section']}"
    )
    lines.append(
        f"- Memo failure mode prevented: "
        f"{audit['memo_handoff']['chapter_07_failure_mode_prevented']}"
    )
    return "\n".join(lines) + "\n"


# --- CLI -------------------------------------------------------------------


def _manifest_from_json(path: Path) -> DeploymentManifest:
    data = json.loads(path.read_text())
    assert isinstance(data, dict)
    # Normalise the prompt_write_paths field to a tuple of strings.
    if "prompt_write_paths" in data:
        data["prompt_write_paths"] = tuple(data["prompt_write_paths"])
    return DeploymentManifest(**data)


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--run-id", required=True)
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument("--manifest-json", required=True, type=Path)
    ap.add_argument("--gate-floor-full", type=int, default=3,
                    help="Minimum Full-compliance property count to pass "
                         "the CI gate (chapter 04: 3 = defensible claim).")
    args = ap.parse_args(argv)

    manifest = _manifest_from_json(args.manifest_json)
    scores = score_manifest(manifest)
    out = args.out_dir / args.run_id
    audit = emit_audit(out, args.run_id, manifest, scores,
                       gate_floor_full=args.gate_floor_full)

    print(f"Run: {args.run_id}")
    print(f"Deployment: {manifest.deployment_name}")
    for s in scores:
        print(f"  [{s.compliance:7s}] {s.name}  "
              f"({len(s.gaps)} gap(s))")
    print(f"Tier: {audit['headline']['tier']}  "
          f"(Full={audit['headline']['full_count']}, "
          f"Partial={audit['headline']['partial_count']}, "
          f"None={audit['headline']['none_count']})")
    print(f"Gate verdict: {audit['gate']['verdict'].upper()}")
    print(f"Artefacts: {out / 'pcc-audit.json'}, {out / 'pcc-audit.md'}")
    return 0 if audit["gate"]["verdict"] == "pass" else 1


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~280 lines. Read it end-to-end — every scorer's gap list cites the specific chapter-04 line it enforces, so the audit stanza is self-defending in a review.

## Step 3 — Author a realistic "PCC-quality" manifest

Write a manifest describing a deployment that approximates PCC's five properties:

```bash
python3 - <<'PY'
import json, pathlib
manifest = {
    "deployment_name": "clinical-triage-assistant-prod",
    "deployment_has_gpu": True,
    "note": "LLM inference on NDm H100 v5; SEV-SNP + H100 CC.",
    # Stateless
    "has_immutable_root_fs": True,
    "prompt_write_paths": [],
    "telemetry_schema": "aggregate_only",
    "cross_request_kv_cache": False,
    "session_key_destroyed_at_end": True,
    # Enforceable
    "kms_gates_session_key_on_attestation": True,
    "measurement_allowlist_pinned": True,
    "policy_version_controlled_and_signed": True,
    "break_glass_decryption_path_exists": False,
    "trust_chain_enumerable": True,
    # No privileged runtime access
    "ssh_or_kubectl_exec_enabled_on_prod_enclave": False,
    "serial_console_enabled": False,
    "debug_flag_runtime_flippable": False,
    "forensics_model": "drain_and_attach",
    # Non-targetability
    "client_identity_terminated_before_enclave": True,
    "routing_is_identity_blind": True,
    "session_stickiness": False,
    "vip_or_dedicated_pool": False,
    "fleet_size": 128,
    # Verifiable transparency
    "deterministic_build": True,
    "image_publicly_inspectable": True,
    "transparency_log_url": "https://transparency.example.internal/pcc",
    "attestation_binds_to_log_entry": True,
    "third_party_research_program": True
}
pathlib.Path("fixtures").mkdir(exist_ok=True)
pathlib.Path("fixtures/manifest-pcc-quality.json").write_text(json.dumps(manifest, indent=2))
print("wrote fixtures/manifest-pcc-quality.json")
PY
```

**Expected:** `wrote fixtures/manifest-pcc-quality.json`.

## Step 4 — Run the audit on the PCC-quality manifest

```bash
python3 pcc_rubric.py \
  --run-id clinical-triage-pcc-quality \
  --manifest-json fixtures/manifest-pcc-quality.json \
  --gate-floor-full 5
```

**Expected:**

```
Run: clinical-triage-pcc-quality
Deployment: clinical-triage-assistant-prod
  [Full   ] stateless_computation_on_personal_data  (0 gap(s))
  [Full   ] enforceable_guarantees                  (0 gap(s))
  [Full   ] no_privileged_runtime_access            (0 gap(s))
  [Full   ] non_targetability                       (0 gap(s))
  [Full   ] verifiable_transparency                 (0 gap(s))
Tier: pcc_quality  (Full=5, Partial=0, None=0)
Gate verdict: PASS
Artefacts: artefacts/clinical-triage-pcc-quality/pcc-audit.json, artefacts/clinical-triage-pcc-quality/pcc-audit.md
```

Open `artefacts/clinical-triage-pcc-quality/pcc-audit.md`. The file is the chapter-04 design-review-template one-pager, ready to attach to a DPIA. Check that each property has its mechanism, gaps (none in this case), and risk-if-not-held line.

## Step 5 — Author a realistic "typical enterprise" manifest with gaps

Now copy the PCC-quality fixture and introduce the chapter-04 "gap most deployments have" against each property — one failure per property:

```bash
python3 - <<'PY'
import json, pathlib
m = json.loads(pathlib.Path("fixtures/manifest-pcc-quality.json").read_text())
m["deployment_name"] = "clinical-triage-assistant-typical"
# Stateless gap: ship the first 500 tokens of each request to APM for latency analysis.
m["prompt_write_paths"] = ["otel://apm.internal/traces?attribute=prompt_prefix"]
m["telemetry_schema"] = "per_request"
# Enforceable gap: a break-glass path for 3 AM incident response.
m["break_glass_decryption_path_exists"] = True
# No-privileged-access gap: kubectl exec enabled on production enclaves.
m["ssh_or_kubectl_exec_enabled_on_prod_enclave"] = True
# Non-targetability gap: VIP dedicated pool for the enterprise customer.
m["vip_or_dedicated_pool"] = True
m["session_stickiness"] = True
# Verifiable transparency gap: no transparency log, no deterministic build.
m["deterministic_build"] = False
m["transparency_log_url"] = ""
m["image_publicly_inspectable"] = False
m["attestation_binds_to_log_entry"] = False
m["third_party_research_program"] = False
pathlib.Path("fixtures/manifest-typical.json").write_text(json.dumps(m, indent=2))
print("wrote fixtures/manifest-typical.json")
PY

python3 pcc_rubric.py \
  --run-id clinical-triage-typical \
  --manifest-json fixtures/manifest-typical.json \
  --gate-floor-full 3
```

**Expected shape:**

```
Run: clinical-triage-typical
  [Partial] stateless_computation_on_personal_data  (2 gap(s))
  [Partial] enforceable_guarantees                  (1 gap(s))
  [Partial] no_privileged_runtime_access            (1 gap(s))
  [Partial] non_targetability                       (2 gap(s))
  [None   ] verifiable_transparency                 (5 gap(s))
Tier: marketing_claim_not_engineering  (Full=0, Partial=4, None=1)
Gate verdict: FAIL
```

The audit markdown now lists each specific gap with the chapter-04 line it violates. Open `artefacts/clinical-triage-typical/pcc-audit.md` and walk the five sections — this is the conversation artefact chapter 04 describes: "Teams that have never done this exercise typically discover gaps in properties 1, 3, and 5." The fixture lands in that archetype.

The gate fails because at least one property is `None` (chapter-04 compliance rule: any `None` is a hard fail, even if the Full count meets the floor).

## Step 6 — Shift the gate and compare

Chapter 04 says a deployment with three Full columns has a defensible claim; one with fewer has a marketing claim. A reviewer can enforce either threshold. Try the "defensible" floor on a borderline manifest:

```bash
python3 - <<'PY'
import json, pathlib
# Author a borderline deployment: three Full properties and two Partial (none None).
m = json.loads(pathlib.Path("fixtures/manifest-pcc-quality.json").read_text())
m["deployment_name"] = "clinical-triage-assistant-borderline"
# Keep Stateless, Enforceable, No-privileged-access Full; drop Non-targetability
# and Verifiable-transparency to Partial.
m["session_stickiness"] = True             # Non-targetability Partial
m["deterministic_build"] = False           # Verifiable-transparency Partial
m["attestation_binds_to_log_entry"] = False
pathlib.Path("fixtures/manifest-borderline.json").write_text(json.dumps(m, indent=2))
PY

python3 pcc_rubric.py \
  --run-id clinical-triage-borderline \
  --manifest-json fixtures/manifest-borderline.json \
  --gate-floor-full 3
```

**Expected:** `Tier: defensible_privacy_claim`, `Gate verdict: PASS`. The chapter-04 "defensible privacy claim for most enterprise buyers" tier is wired to the gate.

Now flip the gate to 5 (require PCC quality) and re-run the same manifest — the gate fails even though there are no `None` properties. The CI pattern: the reviewer sets the floor the deployment is sold at, and the audit proves it.

## Step 7 — Write the test suite

Open `test_pcc_rubric.py` and paste:

```python
"""Tests for the PCC rubric scorer and audit emitter."""
import json
from pathlib import Path

import pytest

from pcc_rubric import (
    DeploymentManifest,
    compliance_headline,
    emit_audit,
    main,
    score_enforceable,
    score_manifest,
    score_no_privileged_access,
    score_non_targetability,
    score_stateless,
    score_verifiable_transparency,
)


def _pcc_quality() -> DeploymentManifest:
    return DeploymentManifest(
        has_immutable_root_fs=True,
        prompt_write_paths=(),
        telemetry_schema="aggregate_only",
        cross_request_kv_cache=False,
        session_key_destroyed_at_end=True,
        kms_gates_session_key_on_attestation=True,
        measurement_allowlist_pinned=True,
        policy_version_controlled_and_signed=True,
        break_glass_decryption_path_exists=False,
        trust_chain_enumerable=True,
        ssh_or_kubectl_exec_enabled_on_prod_enclave=False,
        serial_console_enabled=False,
        debug_flag_runtime_flippable=False,
        forensics_model="drain_and_attach",
        client_identity_terminated_before_enclave=True,
        routing_is_identity_blind=True,
        session_stickiness=False,
        vip_or_dedicated_pool=False,
        fleet_size=128,
        deterministic_build=True,
        image_publicly_inspectable=True,
        transparency_log_url="https://tx.internal/pcc",
        attestation_binds_to_log_entry=True,
        third_party_research_program=True,
        deployment_name="good",
    )


def test_pcc_quality_manifest_scores_all_full():
    scores = score_manifest(_pcc_quality())
    for s in scores:
        assert s.compliance == "Full", (
            f"{s.name} = {s.compliance}; gaps={s.gaps}"
        )
    headline = compliance_headline(scores)
    assert headline["tier"] == "pcc_quality"
    assert headline["full_count"] == 5


def test_apm_prompt_exfiltration_breaks_stateless():
    """Chapter 04's named stateless-property failure: APM forwarding."""
    m = _pcc_quality()
    m.prompt_write_paths = ("otel://apm/traces?attribute=prompt_prefix",)
    m.telemetry_schema = "per_request"
    score = score_stateless(m)
    assert score.compliance != "Full"
    # The chapter-04 'list every write path' cite should appear in a gap.
    assert any("write path" in g for g in score.gaps)


def test_cross_request_kv_cache_breaks_stateless():
    """Chapter 04 names cross-request KV caching verbatim as a failure."""
    m = _pcc_quality()
    m.cross_request_kv_cache = True
    score = score_stateless(m)
    assert score.compliance != "Full"
    assert any("cross-request KV" in g.lower().replace("-", "-")
               or "cross-request kv" in g.lower() for g in score.gaps)


def test_break_glass_breaks_enforceable():
    """Chapter 04: 'no human-privileged escape hatch'."""
    m = _pcc_quality()
    m.break_glass_decryption_path_exists = True
    score = score_enforceable(m)
    assert score.compliance != "Full"
    assert any("break-glass" in g for g in score.gaps)


def test_kubectl_exec_breaks_no_privileged_access():
    """Chapter 04: SSH / kubectl-exec is the archetypal gap for Property 3."""
    m = _pcc_quality()
    m.ssh_or_kubectl_exec_enabled_on_prod_enclave = True
    score = score_no_privileged_access(m)
    assert score.compliance != "Full"


def test_vip_pool_breaks_non_targetability():
    """Chapter 04 names VIP routing verbatim as a targetability vector."""
    m = _pcc_quality()
    m.vip_or_dedicated_pool = True
    score = score_non_targetability(m)
    assert score.compliance != "Full"
    assert any("VIP" in g for g in score.gaps)


def test_no_transparency_log_tanks_verifiable_transparency():
    """Chapter 04 names this as the most-commonly-failing property."""
    m = _pcc_quality()
    m.deterministic_build = False
    m.image_publicly_inspectable = False
    m.transparency_log_url = ""
    m.attestation_binds_to_log_entry = False
    m.third_party_research_program = False
    score = score_verifiable_transparency(m)
    assert score.compliance == "None"


def test_any_none_fails_gate_regardless_of_full_count(tmp_path):
    """Chapter 04 compliance rule: any 'None' is a hard fail."""
    m = _pcc_quality()
    # Four Full properties but Verifiable-transparency = None.
    m.deterministic_build = False
    m.image_publicly_inspectable = False
    m.transparency_log_url = ""
    m.attestation_binds_to_log_entry = False
    m.third_party_research_program = False
    scores = score_manifest(m)
    audit = emit_audit(tmp_path, "run", m, scores, gate_floor_full=3)
    # Full count is 4, which is >= floor 3, but one None still fails.
    assert audit["headline"]["full_count"] == 4
    assert audit["headline"]["none_count"] == 1
    assert audit["gate"]["verdict"] == "fail"


def test_cli_pass_exits_zero(tmp_path):
    manifest_json = tmp_path / "manifest.json"
    manifest_dict = _pcc_quality().__dict__.copy()
    manifest_dict["prompt_write_paths"] = list(
        manifest_dict["prompt_write_paths"])
    manifest_json.write_text(json.dumps(manifest_dict))
    rc = main([
        "--run-id", "test-pass",
        "--out-dir", str(tmp_path),
        "--manifest-json", str(manifest_json),
        "--gate-floor-full", "5",
    ])
    assert rc == 0
    audit = json.loads(
        (tmp_path / "test-pass" / "pcc-audit.json").read_text()
    )
    assert audit["headline"]["tier"] == "pcc_quality"
    assert audit["gate"]["verdict"] == "pass"


def test_cli_fail_exits_one(tmp_path):
    manifest_json = tmp_path / "manifest.json"
    m = _pcc_quality()
    m.deterministic_build = False
    m.image_publicly_inspectable = False
    m.transparency_log_url = ""
    m.attestation_binds_to_log_entry = False
    m.third_party_research_program = False
    md = m.__dict__.copy()
    md["prompt_write_paths"] = list(md["prompt_write_paths"])
    manifest_json.write_text(json.dumps(md))
    rc = main([
        "--run-id", "test-fail",
        "--out-dir", str(tmp_path),
        "--manifest-json", str(manifest_json),
        "--gate-floor-full", "3",
    ])
    assert rc == 1
```

Run it:

```bash
pytest -q test_pcc_rubric.py
```

**Expected:** all tests green in under five seconds.

## Step 8 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **Add the Property-0 meta-check.** Chapter 04's rule of thumb for verifiable transparency applies recursively to the manifest itself: "can a motivated external researcher independently verify that the audit's manifest matches reality?" Add a `manifest_provenance` field to the audit (`manifest_hash`, `signed_by`, `audit_trail_url`) and gate on its presence. The manifest declaration is a claim; chapter 04 Property 5 makes claim-verifiability itself a property.
- **Add the chapter-07 memo-section cross-reference.** For each property, name the chapter-07 memo section (2, 3, 4, or 6) its compliance-and-gap state should land in; emit a `memo_handoff` subsection per property with the section index and a 1-line summary. Chapter 07 Pitfall 4 ("This covers everything") is the failure mode this guards.
- **Add the chapter-01-exclusion cross-reference.** Each chapter-04 property maps back to one of the chapter-01 exclusions (e.g., Property 1 against Exclusion 3 "rollback and replay" and Exclusion 4 "in-enclave bugs"; Property 2 against Exclusion 5 "relying-party policy weakness"). Add an `exclusion_map` sub-block in the audit so a reviewer can trace each property to its chapter-01 trust-model exclusion.
- **Add the chapter-03 hyperscaler fit check.** Take an optional `hyperscaler` field (`"azure"` / `"gcp"` / `"aws_nitro"`) on the manifest; if `aws_nitro` and `deployment_has_gpu`, emit a warning that chapter 03's gotcha "Nitro Enclaves have no mainline GPU access" applies and the deployment likely does not actually have a GPU-side confidential path. Source: chapter 03 AWS Nitro Enclaves gotcha.

Re-run `pytest -q test_pcc_rubric.py` after adding the extension; confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 pcc_rubric.py --run-id clinical-triage-pcc-quality --manifest-json fixtures/manifest-pcc-quality.json --gate-floor-full 5` emits `artefacts/clinical-triage-pcc-quality/pcc-audit.md` and `pcc-audit.json` with `tier=pcc_quality`, exit code 0.
- [ ] `python3 pcc_rubric.py --run-id clinical-triage-typical --manifest-json fixtures/manifest-typical.json --gate-floor-full 3` emits an audit at `tier=marketing_claim_not_engineering` with exit code 1 — any `None` property is a hard fail.
- [ ] Step 6's borderline manifest (three Full, two Partial, zero None) passes at `--gate-floor-full 3` and fails at `--gate-floor-full 5`, matching chapter 04's compliance tiers.
- [ ] `pytest -q test_pcc_rubric.py` is green, including the Step-8 extension.
- [ ] You can state, without rereading chapter 04, (a) which three properties "teams that have never done this exercise typically discover gaps in" (Properties 1, 3, 5 — stateless, no-privileged-access, verifiable transparency), (b) why VIP / dedicated-pool routing is a chapter-04 anti-pattern (the attacker only has to compromise one node in the small pool to see all of that customer's traffic), and (c) why `None` on verifiable transparency is the most-common finding (deterministic builds + public image inspection + transparency logs + research programs are collectively ambitious; most deployments ship with none of them).

Keep the folder — the Markdown audit at `pcc-audit.md` is one of the artefacts that lands in the chapter-07 memo's Section 6 (boundary to the other privacy / security controls) and in the DPIA (mod-111) under the deployment-architecture appendix. It pairs with lab 01's attestation-policy stanza (the enforceable half of Property 2) and lab 03's memo linter (the integrator).
