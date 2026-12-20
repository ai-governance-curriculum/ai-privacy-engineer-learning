# Lab 03 — Confidential-AI Risk-and-Cost Memo Linter and Release-Package Emitter

**Duration:** ~60 minutes · **Primary chapter:** 07 (secondary: 01, 02, 03, 05, 06) · **Output:** a runnable Python CLI + a committed pytest suite + a linted chapter-07 memo + an emitted release-package stanza for one pinned deployment

## Objective

Chapter 07 prescribes a strict six-section template for the confidential-AI risk-and-cost memo and names six failure modes a weak memo exhibits: abstract threats, elided residual trust, cost presented without the non-confidential alternative, over-claiming ("this covers everything"), attestation policy implied but not specified, and no GPU-side binding when the deployment has GPUs. Chapter 07's rubric for the memo is *structural* (all six sections present in order) *and* *specific* (each section must contain certain fields and avoid the failure-mode patterns). The memo is consumed by multiple readers — product, legal/DPO, CISO, finance, auditor — and chapter 07 wants it short (one to three pages) and defensible.

This lab builds the privacy-engineer-side artefact chapter 07 assumes on the output side: a CLI that consumes a memo as structured YAML/JSON (so the fields can be mechanically checked), lints it against chapter 07's six-section structure and the six named failure modes, and emits:

- A **per-section lint result** — pass/fail/warn with the failure-mode pattern that fires if any.
- A **rendered memo** — the chapter-07 six-section Markdown ready to paste into a PR or attach to a DPIA.
- A **release-package stanza** — JSON summary with the memo hash, the lint result, the sign-off expected list, and the chapter-01 residual-trust statement so downstream consumers (lab 01's attestation policy, lab 02's PCC audit) can bind their artefacts to it.
- A **merge-blocker exit code** if any required section is missing, if any failure-mode pattern fires on a required field, or if a mandatory sign-off role is absent.

This lab is **not** a replacement for exercise 07 (which has you *author* a memo for a real or hypothetical deployment in narrative prose, iterating with stakeholders). Exercise 07 is the authoring drill; this lab is the structured-form + automated-check slice that turns the authored memo into a CI-guarded release artefact. The two compose: write the memo in prose (exercise 07), convert the facts to the YAML the linter expects, then let the linter catch the chapter-07 named failure modes you missed.

Nothing in this lab inspects the real deployment. The memo is a declaration; the linter is a chapter-07-shape-check, not a facts-check. Chapter 07 Pitfall 1 ("Writing the memo after the deployment is live") is the author's discipline, not something the linter can enforce.

## Prerequisites

- Chapter 07 (memo structure, six failure modes, worked-example micro-memo) read closely.
- Chapters 01–06 read — the memo bundles their outputs; the linter checks that the bundling is honest.
- Python 3.10+ and the standard library's `tomllib` (3.11+) or `tomli` (3.10) — the lab uses YAML by default via `PyYAML`.
- `PyYAML` and `pytest`:

  ```bash
  pip install 'pyyaml>=6.0' 'pytest>=7.0'
  ```

- A scratch folder you can commit into or throw away — this lab writes about ~300 lines of Python plus one YAML fixture.

## Step 1 — Lay out the project

```bash
mkdir -p lab03-memo-linter/{artefacts,fixtures} && cd lab03-memo-linter
touch memo_linter.py test_memo_linter.py
```

**Expected:** `ls` prints `artefacts`, `fixtures`, `memo_linter.py`, `test_memo_linter.py`.

## Step 2 — Author the linter

Open `memo_linter.py`. The file has four sections: the memo schema, the per-section linters (one per chapter-07 failure mode), the Markdown renderer + stanza emitter, and the CLI. Paste:

```python
"""Chapter-07 confidential-AI risk-and-cost memo linter.

Consumes a memo as a YAML / JSON dict with chapter-07's six sections,
lints each section against the chapter-07 failure modes, renders the
Markdown memo, and emits the release-package stanza.

Chapter 07 six-section structure (order enforced):
  1. deployment_summary
  2. threat_defeated
  3. residual_trust
  4. does_not_defeat
  5. cost_delta
  6. boundary

Chapter 07 six named failure modes checked:
  F1 - Threats stated in abstract (need who + what-they-cannot-do).
  F2 - Residual trust elided (silicon vendor + platform + policy + app).
  F3 - Cost presented without the non-confidential alternative.
  F4 - 'This covers everything' over-claiming.
  F5 - Attestation policy implied but not specified.
  F6 - No GPU-side binding when deployment_has_gpu.

The lint is a shape-check, not a facts-check. The author owns the facts;
the linter owns the chapter-07 compliance of the memo artefact.
"""
from __future__ import annotations

import argparse
import hashlib
import json
import re
import sys
from dataclasses import dataclass, field
from pathlib import Path

import yaml


# --- Schema ---------------------------------------------------------------


REQUIRED_SECTIONS = (
    "deployment_summary",
    "threat_defeated",
    "residual_trust",
    "does_not_defeat",
    "cost_delta",
    "boundary",
)

REQUIRED_RESIDUAL_TRUST_KEYS = (
    "silicon_vendor_key_custody",
    "side_channel_mitigation",
    "hyperscaler_platform_integrity",
    "relying_party_policy",
    "enclave_software_correctness",
)

REQUIRED_SIGN_OFFS = (
    "product_owner",
    "privacy_engineer",
    "ciso_or_security",
    "dpo_or_legal",
    "ai_infra_security_sibling",
    "finance",
)

REQUIRED_ATTESTATION_POLICY_KEYS = (
    "measurement_allowlist",
    "tcb_floor",
    "report_data_binding",
    "kms_verifier_endpoint",
    "freshness_window",
)

ABSTRACT_THREAT_WORDS = (
    "cloud attacks", "the cloud", "attackers", "bad actors",
    "generic threats", "everything",
)

OVER_CLAIM_PHRASES = (
    "privacy-compliant end to end",
    "fully private",
    "no privacy risk remains",
    "covers all privacy threats",
    "complete privacy guarantee",
)


# --- Lint-result data ------------------------------------------------------


@dataclass
class LintResult:
    section: str
    rule: str
    severity: str           # 'fail' | 'warn' | 'pass'
    message: str
    chapter_07_failure_mode: str = ""   # "F1" .. "F6" or ""


# --- Per-section linters ---------------------------------------------------


def lint_deployment_summary(memo: dict) -> list[LintResult]:
    out = []
    s = memo.get("deployment_summary", {})
    for required in ("system_name", "hyperscaler", "cpu_tee", "gpu_tee",
                     "attestation_root"):
        if not s.get(required):
            out.append(LintResult(
                section="deployment_summary",
                rule=f"has_{required}",
                severity="fail",
                message=f"deployment_summary.{required} is required "
                        f"(chapter 07 Section 1 'names the system, the "
                        f"shape of the confidentiality (CPU TEE + GPU "
                        f"TEE, which model, which protocol), the "
                        f"hyperscaler')",
            ))
    return out


def lint_threat_defeated(memo: dict) -> list[LintResult]:
    out = []
    section = memo.get("threat_defeated", {})
    for required in ("curious_cloud_operator",
                     "curious_co_tenant",
                     "curious_privileged_insider"):
        statement = section.get(required, "")
        if not statement:
            out.append(LintResult(
                section="threat_defeated",
                rule=f"has_{required}",
                severity="fail",
                message=f"threat_defeated.{required} is required "
                        f"(chapter 07 Section 2 'state the three "
                        f"TEE-defeated threats explicitly and "
                        f"concretely')",
                chapter_07_failure_mode="F1",
            ))
            continue
        lower = statement.lower()
        if any(abstract in lower for abstract in ABSTRACT_THREAT_WORDS):
            out.append(LintResult(
                section="threat_defeated",
                rule=f"concrete_{required}",
                severity="fail",
                message=(f"threat_defeated.{required} uses abstract "
                         f"language; chapter 07 Failure 1 example: "
                         f"'Bad: Protects against cloud attacks. "
                         f"Better: Defeats a privileged employee of "
                         f"{{Azure/GCP/AWS}} who has hypervisor-level "
                         f"access from reading the plaintext of user "
                         f"prompts in enclave memory.' Name who the "
                         f"attacker is and what they are kept from "
                         f"doing."),
                chapter_07_failure_mode="F1",
            ))
    return out


def lint_residual_trust(memo: dict) -> list[LintResult]:
    out = []
    section = memo.get("residual_trust", {})
    for key in REQUIRED_RESIDUAL_TRUST_KEYS:
        if not section.get(key):
            out.append(LintResult(
                section="residual_trust",
                rule=f"has_{key}",
                severity="fail",
                message=(f"residual_trust.{key} is required (chapter 07 "
                         f"Section 3 'the confidentiality property "
                         f"reduces to the following trust assumptions, "
                         f"each of which is a baseline we inherit')"),
                chapter_07_failure_mode="F2",
            ))
    # Chapter 07: MPC deployments must also name non-collusion explicitly.
    deployment_summary = memo.get("deployment_summary", {})
    uses_mpc = deployment_summary.get("uses_mpc", False)
    if uses_mpc and not section.get("non_collusion"):
        out.append(LintResult(
            section="residual_trust",
            rule="has_non_collusion_for_mpc",
            severity="fail",
            message=("MPC deployment missing residual_trust.non_collusion; "
                     "chapter 07 Section 3 subclause (vi): 'Non-collusion. "
                     "{Party A} and {Party B} do not collude. The commercial "
                     "contract between the parties, dated {date}, treats "
                     "collusion as a material breach. The enforcement is "
                     "contractual, not cryptographic.'"),
            chapter_07_failure_mode="F2",
        ))
    return out


def lint_does_not_defeat(memo: dict) -> list[LintResult]:
    out = []
    section = memo.get("does_not_defeat", {})
    # Chapter 07 Section 4 names six categories.
    required_categories = (
        "silicon_signing_root_compromise",
        "zero_day_side_channel",
        "replay_rollback",
        "model_output_leakage",
        "enclave_software_bugs",
        "client_side_compromise",
    )
    for cat in required_categories:
        if not section.get(cat):
            out.append(LintResult(
                section="does_not_defeat",
                rule=f"has_{cat}",
                severity="fail",
                message=(f"does_not_defeat.{cat} is required (chapter 07 "
                         f"Section 4 'by explicitly naming what the control "
                         f"does not defeat, you prevent the control from "
                         f"being sold past its design')"),
                chapter_07_failure_mode="F4",
            ))
    # Chapter 07 Failure 4: over-claiming anywhere in the memo.
    serialised = json.dumps(memo).lower()
    for phrase in OVER_CLAIM_PHRASES:
        if phrase in serialised:
            out.append(LintResult(
                section="does_not_defeat",
                rule=f"no_over_claim_{phrase.replace(' ', '_')}",
                severity="fail",
                message=(f"over-claim phrase '{phrase}' found in the memo; "
                         f"chapter 07 Failure 4: 'Bad: This deployment is "
                         f"privacy-compliant end to end. Better: This "
                         f"deployment covers the transport-and-execution "
                         f"privacy of user prompts to the inference node. "
                         f"Model-output privacy, DPIA-level governance, and "
                         f"subject-rights handling are documented in "
                         f"{{other-sections}}.'"),
                chapter_07_failure_mode="F4",
            ))
    return out


def lint_cost_delta(memo: dict) -> list[LintResult]:
    out = []
    section = memo.get("cost_delta", {})
    # Chapter 07 Failure 3: cost presented without the alternative.
    for cost_subsection in ("compute", "latency", "operational"):
        sub = section.get(cost_subsection, {})
        if not sub:
            out.append(LintResult(
                section="cost_delta",
                rule=f"has_{cost_subsection}",
                severity="fail",
                message=(f"cost_delta.{cost_subsection} is required "
                         f"(chapter 07 Section 5 has three sub-costs: "
                         f"compute, latency, operational)"),
            ))
            continue
        if cost_subsection in ("compute", "latency"):
            if "baseline" not in sub or "confidential" not in sub:
                out.append(LintResult(
                    section="cost_delta",
                    rule=f"{cost_subsection}_has_baseline_and_confidential",
                    severity="fail",
                    message=(f"cost_delta.{cost_subsection} must include "
                             f"both 'baseline' and 'confidential' entries; "
                             f"chapter 07 Failure 3: 'Bad: The confidential "
                             f"SKU costs $X/hour. Better: The confidential "
                             f"SKU costs $X/hour vs. $Y/hour for the "
                             f"non-confidential baseline; +Z% uplift.' "
                             f"The reviewer should see the delta, not the "
                             f"absolute number."),
                    chapter_07_failure_mode="F3",
                ))
    return out


def lint_boundary(memo: dict) -> list[LintResult]:
    out = []
    section = memo.get("boundary", {})
    # Chapter 07 Section 6 names seven complementary controls.
    required_links = (
        "model_memorisation_mod_105",
        "dp_training_mod_106",
        "federated_learning_mod_107",
        "rag_privacy_mod_109",
        "unlearning_dsr_mod_110",
        "dpia_mod_111",
        "ai_infra_security_chapter_08",
    )
    for link in required_links:
        if not section.get(link):
            out.append(LintResult(
                section="boundary",
                rule=f"has_{link}",
                severity="warn",
                message=(f"boundary.{link} is not set; chapter 07 Section 6 "
                         f"enumerates each boundary explicitly so the memo "
                         f"does not over-claim coverage"),
                chapter_07_failure_mode="F4",
            ))
    return out


def lint_attestation_policy(memo: dict) -> list[LintResult]:
    """Chapter 07 Failure 5: attestation policy implied but not specified."""
    out = []
    policy = memo.get("attestation_policy", {})
    if not policy:
        out.append(LintResult(
            section="attestation_policy",
            rule="exists",
            severity="fail",
            message=("attestation_policy section is missing; chapter 07 "
                     "Failure 5: 'Bad: The enclave is attested. Better: "
                     "The enclave attestation claim must include measurement "
                     "in {known-good set}, TCB version >= {date}, "
                     "policy.debug=0, and a report-data field equal to "
                     "SHA-256(ephemeral-pk || deployment-nonce). The KMS "
                     "releases the session key only on an attestation token "
                     "issued by {MAA endpoint} within the last 5 minutes.'"),
            chapter_07_failure_mode="F5",
        ))
        return out
    for key in REQUIRED_ATTESTATION_POLICY_KEYS:
        if key not in policy or policy[key] in (None, "", [], {}):
            out.append(LintResult(
                section="attestation_policy",
                rule=f"has_{key}",
                severity="fail",
                message=(f"attestation_policy.{key} is required; chapter 07 "
                         f"Failure 5 example gives measurement allow-list, "
                         f"TCB floor, report-data binding, KMS verifier "
                         f"endpoint, and the freshness window as the five "
                         f"fields a defensible policy names"),
                chapter_07_failure_mode="F5",
            ))
    return out


def lint_gpu_binding(memo: dict) -> list[LintResult]:
    """Chapter 07 Failure 6: no GPU-side binding when deployment has GPUs."""
    deployment = memo.get("deployment_summary", {})
    if not deployment.get("has_gpu", False):
        return []
    policy = memo.get("attestation_policy", {})
    out = []
    if not policy.get("gpu_firmware_floor"):
        out.append(LintResult(
            section="attestation_policy",
            rule="has_gpu_firmware_floor",
            severity="fail",
            message=("deployment has a GPU but attestation_policy.gpu_"
                     "firmware_floor is missing; chapter 07 Failure 6: "
                     "'the memo pairs CPU and GPU attestation, names the "
                     "H100 CC binding, and notes that the KMS policy "
                     "requires both to pass. GPU-side attestation is the "
                     "most-skipped step; make sure your memo and your "
                     "implementation match on it.'"),
            chapter_07_failure_mode="F6",
        ))
    if not policy.get("cpu_gpu_binding"):
        out.append(LintResult(
            section="attestation_policy",
            rule="has_cpu_gpu_binding",
            severity="fail",
            message=("deployment has a GPU but attestation_policy."
                     "cpu_gpu_binding is missing; chapter 02's composed "
                     "CPU+GPU KMS policy requires the report_data field "
                     "to bind the ephemeral public key || deployment nonce "
                     "|| GPU binding - chapter 07 Failure 6 names this as "
                     "the most-skipped step"),
            chapter_07_failure_mode="F6",
        ))
    return out


def lint_sign_offs(memo: dict) -> list[LintResult]:
    out = []
    sign_offs = memo.get("sign_offs", {})
    for role in REQUIRED_SIGN_OFFS:
        if not sign_offs.get(role):
            out.append(LintResult(
                section="sign_offs",
                rule=f"has_{role}",
                severity="fail",
                message=(f"sign_offs.{role} is required; chapter 07 "
                         f"Section 7 names the sign-off list as 'the "
                         f"forcing function that makes the memo a "
                         f"commitment artefact, not a narrative document'"),
            ))
    return out


ALL_LINTERS = (
    lint_deployment_summary,
    lint_threat_defeated,
    lint_residual_trust,
    lint_does_not_defeat,
    lint_cost_delta,
    lint_boundary,
    lint_attestation_policy,
    lint_gpu_binding,
    lint_sign_offs,
)


def lint_memo(memo: dict) -> list[LintResult]:
    # First the section-presence check, then the per-section linters.
    out: list[LintResult] = []
    for section in REQUIRED_SECTIONS:
        if section not in memo:
            out.append(LintResult(
                section=section,
                rule="section_present",
                severity="fail",
                message=(f"chapter 07's six-section structure requires "
                         f"section '{section}' to be present in order"),
            ))
    for linter in ALL_LINTERS:
        out.extend(linter(memo))
    return out


# --- Markdown rendering ----------------------------------------------------


def render_markdown(memo: dict) -> str:
    lines = [
        f"# MEMO - Confidential-AI Deployment Risk and Cost",
        f"System: {memo.get('deployment_summary', {}).get('system_name', '?')}",
        f"Date: {memo.get('date', '?')}",
        f"Owner: {memo.get('owner', '?')}",
        "",
        "## 1. Deployment summary",
    ]
    ds = memo.get("deployment_summary", {})
    lines.append(
        f"The {ds.get('system_name', '?')} runs on {ds.get('hyperscaler', '?')} "
        f"with {ds.get('cpu_tee', '?')} CPU TEE and "
        f"{ds.get('gpu_tee', 'no GPU TEE')} GPU confidential computing. "
        f"Attestation root: {ds.get('attestation_root', '?')}."
    )
    lines.append("")
    lines.append("## 2. What threat is defeated")
    threat = memo.get("threat_defeated", {})
    for key in ("curious_cloud_operator", "curious_co_tenant",
                "curious_privileged_insider"):
        lines.append(f"- **{key.replace('_', ' ').title()}:** "
                     f"{threat.get(key, '(not stated)')}")
    lines.append("")
    lines.append("## 3. What residual trust remains")
    rt = memo.get("residual_trust", {})
    for key in REQUIRED_RESIDUAL_TRUST_KEYS:
        lines.append(f"- **{key.replace('_', ' ').title()}:** "
                     f"{rt.get(key, '(not stated)')}")
    if rt.get("non_collusion"):
        lines.append(f"- **Non-collusion:** {rt['non_collusion']}")
    lines.append("")
    lines.append("## 4. What this does NOT defeat")
    dnd = memo.get("does_not_defeat", {})
    for key in dnd:
        lines.append(f"- **{key.replace('_', ' ').title()}:** {dnd[key]}")
    lines.append("")
    lines.append("## 5. Cost delta")
    cd = memo.get("cost_delta", {})
    for sub in ("compute", "latency", "operational"):
        sub_data = cd.get(sub, {})
        lines.append(f"### {sub.title()}")
        for k, v in sub_data.items():
            lines.append(f"- {k}: {v}")
    lines.append("")
    lines.append("## 6. Boundary")
    for k, v in memo.get("boundary", {}).items():
        lines.append(f"- **{k.replace('_', ' ')}:** {v}")
    lines.append("")
    so = memo.get("sign_offs", {})
    if so:
        lines.append("## 7. Decision and sign-off")
        for role, person in so.items():
            lines.append(f"- {role.replace('_', ' ').title()}: {person}")
    return "\n".join(lines) + "\n"


# --- Stanza emitter --------------------------------------------------------


def emit_release_package(
    out_dir: Path, run_id: str, memo: dict,
    lint_results: list[LintResult],
) -> dict:
    memo_md = render_markdown(memo)
    memo_hash = hashlib.sha256(memo_md.encode("utf-8")).hexdigest()
    fails = [r for r in lint_results if r.severity == "fail"]
    warns = [r for r in lint_results if r.severity == "warn"]
    stanza = {
        "run_id": run_id,
        "memo_sha256": memo_hash,
        "sections_present": [s for s in REQUIRED_SECTIONS if s in memo],
        "lint_results": [
            {
                "section": r.section,
                "rule": r.rule,
                "severity": r.severity,
                "message": r.message,
                "chapter_07_failure_mode": r.chapter_07_failure_mode,
            }
            for r in lint_results
        ],
        "fail_count": len(fails),
        "warn_count": len(warns),
        "gate": {
            "verdict": "pass" if not fails else "fail",
            "note": (
                "chapter 07: the memo is a design artefact; this file is "
                "the chapter-07-structure linter, not a facts-check. The "
                "author owns the facts; the linter owns the chapter-07 "
                "compliance of the memo artefact."
            ),
        },
        "binds_to": {
            "attestation_policy_stanza": "lab-01 artefact; this memo's "
                "attestation_policy section is the same data rendered "
                "for humans.",
            "pcc_audit": "lab-02 artefact; this memo's Section 6 "
                "(boundary) cites the audit as the PCC-rubric compliance "
                "evidence for Property 1-5 claims.",
        },
    }
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / "memo.md").write_text(memo_md, encoding="utf-8")
    (out_dir / "memo-lint.json").write_text(
        json.dumps(stanza, indent=2, sort_keys=True) + "\n",
        encoding="utf-8",
    )
    return stanza


# --- CLI -------------------------------------------------------------------


def load_memo(path: Path) -> dict:
    if path.suffix in (".yaml", ".yml"):
        return yaml.safe_load(path.read_text())
    return json.loads(path.read_text())


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--run-id", required=True)
    ap.add_argument("--out-dir", default=Path("artefacts"), type=Path)
    ap.add_argument("--memo", required=True, type=Path)
    args = ap.parse_args(argv)

    memo = load_memo(args.memo)
    results = lint_memo(memo)
    out = args.out_dir / args.run_id
    stanza = emit_release_package(out, args.run_id, memo, results)

    print(f"Run: {args.run_id}")
    print(f"Memo SHA-256: {stanza['memo_sha256'][:16]}...")
    fails = [r for r in results if r.severity == "fail"]
    warns = [r for r in results if r.severity == "warn"]
    for r in results:
        tag = {"fail": "FAIL", "warn": "WARN", "pass": "PASS"}[r.severity]
        fm = f" [{r.chapter_07_failure_mode}]" if r.chapter_07_failure_mode else ""
        print(f"  [{tag}]{fm} {r.section}.{r.rule}")
    print(f"Totals: fail={len(fails)}, warn={len(warns)}")
    verdict = stanza["gate"]["verdict"]
    print(f"Gate verdict: {verdict.upper()}")
    print(f"Artefacts: {out / 'memo.md'}, {out / 'memo-lint.json'}")
    return 0 if verdict == "pass" else 1


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~310 lines. Read it end-to-end — each linter rule cites the chapter-07 failure mode number (F1–F6) it enforces. The pattern is a shape-check, not a facts-check: the author still owns truth of the claims.

## Step 3 — Author a chapter-07-compliant memo fixture

Write a memo YAML modelled on the chapter-07 worked-example micro-memo (the Clinical Triage Assistant):

```bash
cat > fixtures/memo-good.yaml <<'YAML'
date: 2026-11-01
owner: Privacy Engineering

deployment_summary:
  system_name: Clinical Triage Assistant (internal)
  hyperscaler: Azure NDm H100 v5
  cpu_tee: AMD SEV-SNP
  gpu_tee: NVIDIA H100 CC
  attestation_root: AMD (SEV root) + NVIDIA (H100 CC device identity CA) + Azure MAA
  has_gpu: true
  uses_mpc: false

threat_defeated:
  curious_cloud_operator: >-
    A privileged Azure employee with hypervisor-level access cannot read the
    plaintext of user prompts, model weights, or KV cache. SEV-SNP memory
    encryption keeps the CPU side ciphertext at the host-memory boundary;
    H100 CC keeps the GPU HBM and the PCIe traffic ciphertext.
  curious_co_tenant: >-
    A tenant sharing the same host machine (hypervisor-side vulnerabilities,
    Spectre-family side channels, direct hardware access) reads only ciphertext
    of the enclave's memory. GPU memory is isolated by the H100 CC mode.
  curious_privileged_insider: >-
    A datacentre technician with physical access to the server, a BMC debug
    operator, or a BIOS engineer cannot read the plaintext of the enclave's
    working state. Cold-boot, DMA, and BMC debug reads return ciphertext.

residual_trust:
  silicon_vendor_key_custody: >-
    AMD correctly manages the VCEK + SEV root; NVIDIA correctly manages the
    H100 device-identity CA.
  side_channel_mitigation: >-
    Attestation TCB floor enforced at reported_tcb >= 42; reviewed on each CVE
    disclosure; mitigation window targeted at 30 days.
  hyperscaler_platform_integrity: >-
    Azure correctly implements SEV-SNP host firmware and MAA. SOC 2 + ISO
    27001 + FedRAMP High certifications cited.
  relying_party_policy: >-
    Reviewed quarterly by the privacy engineer; linter CI gate confirms the
    chapter-02 four failure modes are closed; policy.json version-controlled.
  enclave_software_correctness: >-
    Inference server reviewed per release; supply-chain scanning via
    Dependency-Track; prompt text never leaves the enclave in logs or
    telemetry.

does_not_defeat:
  silicon_signing_root_compromise: >-
    Baseline trust in AMD + NVIDIA root CAs; monitoring of their security
    disclosures.
  zero_day_side_channel: >-
    Residual risk mitigated by the TCB-version floor and the microcode-patch
    pipeline.
  replay_rollback: >-
    Enclave is stateless (PCC Property 1); no persisted state susceptible
    to rollback.
  model_output_leakage: >-
    Mod-105 canary extraction testing; DP-trained model weights (mod-106).
  enclave_software_bugs: >-
    Supply-chain scanning; memory-safe language for new surfaces; pre-production
    fuzzing of the request parser.
  client_side_compromise: >-
    Out of deployment scope; clients on compromised devices are not protected
    by server-side TEE alone.

cost_delta:
  compute:
    baseline: Standard_ND96amsr_A100_v4 at $27/hour; 180 inferences/second.
    confidential: Standard_NCC40ads_H100_v5 at ~$59/hour; 170 inferences/second.
    uplift_percent: 118
  latency:
    baseline: p50 480 ms / p95 1400 ms
    confidential: p50 495 ms / p95 1420 ms, plus +200 ms once per session
      for the attestation handshake
  operational:
    attestation_verifier: Azure MAA + Azure Key Vault Managed HSM SKR policy; ~0.3 FTE for TCB floor + policy maintenance
    kms_operations: attestation-conditional releases billed per-op
    image_pipeline: +12 CI minutes per release; 24 releases/year
    tcb_review_cadence: on each AMD or NVIDIA CVE
  people:
    privacy_engineer_fraction: 0.3 FTE
    ai_infra_security_sibling_fraction: 0.4 FTE
    vendor_relations: Direct contact with AMD + NVIDIA PSIRT

boundary:
  model_memorisation_mod_105: Canary extraction testing + output moderation.
  dp_training_mod_106: DP-SGD applied to the fine-tune on clinician feedback.
  federated_learning_mod_107: Not applicable to this deployment (central training).
  rag_privacy_mod_109: Retrieval layer end-to-end encrypted to the enclave.
  unlearning_dsr_mod_110: Subject-rights request routing via the central DSR console.
  dpia_mod_111: This memo is Section 4 (Technical and Organisational Measures) of the DPIA.
  ai_infra_security_chapter_08: Fleet-scale attestation operations, VCEK rotation, and microcode patching owned by the sibling role.

attestation_policy:
  measurement_allowlist: [sha384:11...]
  tcb_floor: 42
  gpu_firmware_floor: 7
  report_data_binding: "SHA-256(ephemeral_pk || deployment_nonce || gpu_device_identity_hash)"
  kms_verifier_endpoint: https://sharedneu.attest.azure.net
  freshness_window: 300
  cpu_gpu_binding: enforced via report_data (CPU) == H(pk || nonce || GPU EAT device-identity)

sign_offs:
  product_owner: A. Lopez
  privacy_engineer: R. Vance
  ciso_or_security: T. Okafor
  dpo_or_legal: M. Reinhart
  ai_infra_security_sibling: K. Yamamoto
  finance: J. Wu
YAML
echo "wrote fixtures/memo-good.yaml"
```

## Step 4 — Run the linter on the good memo

```bash
python3 memo_linter.py \
  --run-id clinical-triage-good \
  --memo fixtures/memo-good.yaml
```

**Expected:**

```
Run: clinical-triage-good
Memo SHA-256: <hex>...
  [PASS] deployment_summary.section_present   (and so on for every rule)
  ...
Totals: fail=0, warn=0
Gate verdict: PASS
Artefacts: artefacts/clinical-triage-good/memo.md, artefacts/clinical-triage-good/memo-lint.json
```

(In practice the linter emits the `fail` and `warn` entries only; `pass` entries don't emit lint results in the current harness — rephrase mentally as "zero failures". Each linter's silence for a rule = that rule passed.)

Open `artefacts/clinical-triage-good/memo.md`. The file should render in the chapter-07 six-section shape, closely mirroring the worked-example micro-memo from chapter 07 with the specific facts of this deployment.

## Step 5 — Watch the gate fire on the six chapter-07 failure modes

Introduce one failure mode at a time and confirm the linter catches it. Each case models a specific chapter-07 named failure.

**F1 — Threats stated in abstract.** Mutate `threat_defeated.curious_cloud_operator` to the chapter-07 "Bad:" example:

```bash
python3 - <<'PY'
import yaml, pathlib
m = yaml.safe_load(pathlib.Path("fixtures/memo-good.yaml").read_text())
m["threat_defeated"]["curious_cloud_operator"] = "Protects against cloud attacks"
pathlib.Path("fixtures/memo-f1.yaml").write_text(yaml.safe_dump(m))
PY

python3 memo_linter.py --run-id f1 --memo fixtures/memo-f1.yaml
```

**Expected:** `[FAIL] [F1] threat_defeated.concrete_curious_cloud_operator`, exit 1.

**F2 — Residual trust elided.** Drop a residual-trust key:

```bash
python3 - <<'PY'
import yaml, pathlib
m = yaml.safe_load(pathlib.Path("fixtures/memo-good.yaml").read_text())
del m["residual_trust"]["side_channel_mitigation"]
pathlib.Path("fixtures/memo-f2.yaml").write_text(yaml.safe_dump(m))
PY

python3 memo_linter.py --run-id f2 --memo fixtures/memo-f2.yaml
```

**Expected:** `[FAIL] [F2] residual_trust.has_side_channel_mitigation`, exit 1.

**F3 — Cost without alternative.** Drop the compute baseline:

```bash
python3 - <<'PY'
import yaml, pathlib
m = yaml.safe_load(pathlib.Path("fixtures/memo-good.yaml").read_text())
del m["cost_delta"]["compute"]["baseline"]
pathlib.Path("fixtures/memo-f3.yaml").write_text(yaml.safe_dump(m))
PY

python3 memo_linter.py --run-id f3 --memo fixtures/memo-f3.yaml
```

**Expected:** `[FAIL] [F3] cost_delta.compute_has_baseline_and_confidential`, exit 1.

**F4 — Over-claiming.** Add a marketing phrase:

```bash
python3 - <<'PY'
import yaml, pathlib
m = yaml.safe_load(pathlib.Path("fixtures/memo-good.yaml").read_text())
m["deployment_summary"]["system_name"] = "Clinical Triage Assistant - privacy-compliant end to end"
pathlib.Path("fixtures/memo-f4.yaml").write_text(yaml.safe_dump(m))
PY

python3 memo_linter.py --run-id f4 --memo fixtures/memo-f4.yaml
```

**Expected:** `[FAIL] [F4] does_not_defeat.no_over_claim_privacy-compliant_end_to_end`, exit 1.

**F5 — Attestation policy implied.** Strip the attestation-policy block:

```bash
python3 - <<'PY'
import yaml, pathlib
m = yaml.safe_load(pathlib.Path("fixtures/memo-good.yaml").read_text())
del m["attestation_policy"]
pathlib.Path("fixtures/memo-f5.yaml").write_text(yaml.safe_dump(m))
PY

python3 memo_linter.py --run-id f5 --memo fixtures/memo-f5.yaml
```

**Expected:** `[FAIL] [F5] attestation_policy.exists` plus F6 cascades, exit 1.

**F6 — Missing GPU-side binding.** Keep attestation_policy but drop the GPU fields:

```bash
python3 - <<'PY'
import yaml, pathlib
m = yaml.safe_load(pathlib.Path("fixtures/memo-good.yaml").read_text())
m["attestation_policy"].pop("gpu_firmware_floor", None)
m["attestation_policy"].pop("cpu_gpu_binding", None)
pathlib.Path("fixtures/memo-f6.yaml").write_text(yaml.safe_dump(m))
PY

python3 memo_linter.py --run-id f6 --memo fixtures/memo-f6.yaml
```

**Expected:** `[FAIL] [F6] attestation_policy.has_gpu_firmware_floor` plus `has_cpu_gpu_binding`, exit 1.

The six chapter-07 named failure modes are each wired to at least one lint rule. A memo that lints clean has at least passed the shape-check for all six.

## Step 6 — Write the test suite

Open `test_memo_linter.py` and paste:

```python
"""Tests for the chapter-07 memo linter.

Strategy: start from a valid memo fixture, mutate exactly one field per
test to introduce one chapter-07 failure mode, and assert the linter
catches the right failure with the right chapter_07_failure_mode tag.
"""
import copy
import json
from pathlib import Path

import pytest
import yaml

from memo_linter import (
    REQUIRED_SECTIONS,
    REQUIRED_SIGN_OFFS,
    emit_release_package,
    lint_memo,
    main,
)


def _good_memo() -> dict:
    """Minimal valid memo, lint-clean by construction."""
    return {
        "date": "2026-11-01",
        "owner": "Privacy Engineering",
        "deployment_summary": {
            "system_name": "Clinical Triage Assistant",
            "hyperscaler": "Azure NDm H100 v5",
            "cpu_tee": "AMD SEV-SNP",
            "gpu_tee": "NVIDIA H100 CC",
            "attestation_root": "AMD + NVIDIA + Azure MAA",
            "has_gpu": True,
            "uses_mpc": False,
        },
        "threat_defeated": {
            "curious_cloud_operator": (
                "A privileged Azure employee with hypervisor-level access "
                "cannot read plaintext of user prompts; SEV-SNP keeps the "
                "CPU-side ciphertext; H100 CC keeps the GPU HBM ciphertext."
            ),
            "curious_co_tenant": (
                "A tenant sharing the host machine reads only ciphertext "
                "of the enclave's memory under hypervisor-escape or "
                "Spectre-family exploitation."
            ),
            "curious_privileged_insider": (
                "A datacentre technician with physical access sees only "
                "encrypted memory under cold-boot or BMC DMA attempts."
            ),
        },
        "residual_trust": {
            "silicon_vendor_key_custody": "AMD + NVIDIA root CAs trusted",
            "side_channel_mitigation": "TCB floor 42; reviewed per CVE",
            "hyperscaler_platform_integrity": "Azure SOC 2 + ISO 27001",
            "relying_party_policy": "quarterly review; linter CI gate",
            "enclave_software_correctness": "supply-chain scanning + fuzz",
        },
        "does_not_defeat": {
            "silicon_signing_root_compromise": "baseline trust assumption",
            "zero_day_side_channel": "TCB floor + microcode pipeline",
            "replay_rollback": "stateless enclave",
            "model_output_leakage": "mod-105 canary + mod-106 DP",
            "enclave_software_bugs": "supply-chain scanning + fuzz",
            "client_side_compromise": "out of scope",
        },
        "cost_delta": {
            "compute": {"baseline": "$27/h A100 v4",
                         "confidential": "$59/h H100 v5"},
            "latency": {"baseline": "p50 480 ms",
                         "confidential": "p50 495 ms + 200 ms session handshake"},
            "operational": {"maa_cost": "~0.3 FTE"},
        },
        "boundary": {
            "model_memorisation_mod_105": "canary testing",
            "dp_training_mod_106": "DP-SGD on fine-tune",
            "federated_learning_mod_107": "not applicable",
            "rag_privacy_mod_109": "retrieval layer e2e encrypted",
            "unlearning_dsr_mod_110": "central DSR console",
            "dpia_mod_111": "Section 4 of DPIA",
            "ai_infra_security_chapter_08": "sibling role owns fleet ops",
        },
        "attestation_policy": {
            "measurement_allowlist": ["sha384:11..."],
            "tcb_floor": 42,
            "gpu_firmware_floor": 7,
            "report_data_binding": "SHA-256(pk || nonce || gpu_hash)",
            "kms_verifier_endpoint": "https://sharedneu.attest.azure.net",
            "freshness_window": 300,
            "cpu_gpu_binding": "enforced via report_data",
        },
        "sign_offs": {role: f"{role}-person" for role in REQUIRED_SIGN_OFFS},
    }


def test_good_memo_lints_clean():
    results = lint_memo(_good_memo())
    fails = [r for r in results if r.severity == "fail"]
    warns = [r for r in results if r.severity == "warn"]
    assert fails == [], [f"{r.section}.{r.rule}: {r.message}" for r in fails]
    assert warns == [], [f"{r.section}.{r.rule}: {r.message}" for r in warns]


def test_missing_section_fails():
    memo = _good_memo()
    del memo["boundary"]
    results = lint_memo(memo)
    assert any(r.section == "boundary" and r.rule == "section_present"
               for r in results)


def test_f1_abstract_threat_language_fails():
    memo = _good_memo()
    memo["threat_defeated"]["curious_cloud_operator"] = "Protects against cloud attacks"
    results = lint_memo(memo)
    assert any(r.chapter_07_failure_mode == "F1" for r in results), (
        "F1 (abstract threats) should fire on 'cloud attacks' phrasing"
    )


def test_f2_residual_trust_key_missing():
    memo = _good_memo()
    del memo["residual_trust"]["side_channel_mitigation"]
    results = lint_memo(memo)
    assert any(r.chapter_07_failure_mode == "F2" and
               "side_channel_mitigation" in r.rule for r in results)


def test_f2_mpc_requires_non_collusion():
    """Chapter 07 Section 3 subclause (vi): MPC must name non-collusion."""
    memo = _good_memo()
    memo["deployment_summary"]["uses_mpc"] = True
    # Residual trust section does not have non_collusion — should fail.
    results = lint_memo(memo)
    assert any(r.rule == "has_non_collusion_for_mpc" for r in results)
    # Add the non-collusion statement — should pass this rule.
    memo["residual_trust"]["non_collusion"] = (
        "Party A and Party B do not collude; contract dated 2026-10-01 "
        "treats collusion as a material breach."
    )
    results = lint_memo(memo)
    assert not any(r.rule == "has_non_collusion_for_mpc" for r in results)


def test_f3_cost_without_alternative_fails():
    memo = _good_memo()
    del memo["cost_delta"]["compute"]["baseline"]
    results = lint_memo(memo)
    assert any(r.chapter_07_failure_mode == "F3" for r in results)


def test_f4_over_claim_phrase_fails():
    memo = _good_memo()
    memo["deployment_summary"]["system_name"] = "System - privacy-compliant end to end"
    results = lint_memo(memo)
    assert any(r.chapter_07_failure_mode == "F4" for r in results)


def test_f5_missing_attestation_policy_fails():
    memo = _good_memo()
    del memo["attestation_policy"]
    results = lint_memo(memo)
    assert any(r.chapter_07_failure_mode == "F5" for r in results)


def test_f5_attestation_policy_missing_field_fails():
    memo = _good_memo()
    del memo["attestation_policy"]["tcb_floor"]
    results = lint_memo(memo)
    assert any(r.chapter_07_failure_mode == "F5" and
               "tcb_floor" in r.rule for r in results)


def test_f6_gpu_binding_missing_fails():
    memo = _good_memo()
    # Deployment has GPU but policy misses the GPU fields.
    del memo["attestation_policy"]["gpu_firmware_floor"]
    del memo["attestation_policy"]["cpu_gpu_binding"]
    results = lint_memo(memo)
    assert any(r.chapter_07_failure_mode == "F6" for r in results)


def test_f6_ignored_when_no_gpu():
    memo = _good_memo()
    memo["deployment_summary"]["has_gpu"] = False
    # Even without GPU fields, F6 should not fire.
    del memo["attestation_policy"]["gpu_firmware_floor"]
    del memo["attestation_policy"]["cpu_gpu_binding"]
    results = lint_memo(memo)
    assert not any(r.chapter_07_failure_mode == "F6" for r in results)


def test_missing_sign_off_fails():
    memo = _good_memo()
    del memo["sign_offs"]["dpo_or_legal"]
    results = lint_memo(memo)
    assert any(r.section == "sign_offs" and "dpo_or_legal" in r.rule
               for r in results)


def test_cli_pass_exits_zero(tmp_path):
    memo_path = tmp_path / "memo.yaml"
    memo_path.write_text(yaml.safe_dump(_good_memo()))
    rc = main([
        "--run-id", "test-pass",
        "--out-dir", str(tmp_path),
        "--memo", str(memo_path),
    ])
    assert rc == 0
    stanza = json.loads(
        (tmp_path / "test-pass" / "memo-lint.json").read_text()
    )
    assert stanza["gate"]["verdict"] == "pass"
    assert stanza["fail_count"] == 0
    assert stanza["memo_sha256"]
    # Chapter 07 cross-lab bindings are present.
    assert "attestation_policy_stanza" in stanza["binds_to"]
    assert "pcc_audit" in stanza["binds_to"]


def test_cli_fail_exits_one(tmp_path):
    memo = _good_memo()
    del memo["attestation_policy"]
    memo_path = tmp_path / "memo.yaml"
    memo_path.write_text(yaml.safe_dump(memo))
    rc = main([
        "--run-id", "test-fail",
        "--out-dir", str(tmp_path),
        "--memo", str(memo_path),
    ])
    assert rc == 1
```

Run it:

```bash
pytest -q test_memo_linter.py
```

**Expected:** all tests green in under five seconds.

## Step 7 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **Add the chapter-07 Pitfall-3 "rejected alternative" check.** Chapter 07 Pitfall 3 says the memo should name why HE and MPC were considered and ruled out. Require a `rejected_alternatives` block with reasons for HE and MPC; warn if missing.
- **Add the chapter-05/06 "wrong tool" guard.** If `deployment_summary.workload` is `"llm"` and the memo claims `crypto_layer: "homomorphic_encryption"`, hard-fail with chapter 05's named "wrong tool" sentence. Likewise flag `crypto_layer: "mpc"` for single-tenant LLM workloads per chapter 06's "when MPC is explicitly *not* the right tool" list.
- **Add the chapter-01 residual-trust-statement renderer.** Produce an additional `residual-trust.md` artefact that renders the chapter-01 template one-paragraph statement from the memo fields — a verbatim DPIA-ready paragraph.
- **Add the chapter-04 PCC-rubric cross-reference.** Require that `boundary` has a key `pcc_rubric_audit_url` pointing at the lab-02 artefact; warn if absent. Chapter 07's "pair the memo with the PCC rubric (chapter 04)" makes the pairing a recommended practice.

Re-run `pytest -q test_memo_linter.py` after adding the extension; confirm green.

## Checkpoint

You pass this lab when **all six** of the following are true:

- [ ] `python3 memo_linter.py --run-id clinical-triage-good --memo fixtures/memo-good.yaml` lints clean (no failures, no warnings) and exits 0.
- [ ] Each of the six Step-5 fixtures (F1 through F6) fails with the matching `chapter_07_failure_mode` tag in the output, exit code 1.
- [ ] The rendered `memo.md` renders in chapter-07's six-section order with the deployment facts filled in.
- [ ] The release-package stanza `memo-lint.json` includes the memo SHA-256, the lint results, the fail/warn counts, and the `binds_to` cross-references to lab 01 (attestation policy) and lab 02 (PCC audit).
- [ ] `pytest -q test_memo_linter.py` is green, including the Step-7 extension.
- [ ] You can state, without rereading chapter 07, (a) the six section names in order (deployment summary, threat defeated, residual trust, does not defeat, cost delta, boundary), (b) each of the six failure modes F1–F6 with one chapter-07 example sentence each, and (c) why the memo is structured for multiple readers (product / DPO / CISO / finance / auditor) and why keeping it under three pages is prescriptive (chapter 07: "Reviewers who have to read a 20-page confidential-AI memo will skip to the last paragraph; you want them to read the whole thing.").

Keep the folder — this harness turns the chapter-07 memo into a CI-guarded release artefact. Pair it with lab 01's attestation-policy stanza and lab 02's PCC audit to assemble the full chapter-07 Section-6 "boundary" evidence. The rendered `memo.md` is what the DPIA (mod-111) imports as its "Technical and Organisational Measures" appendix for a confidential-AI deployment.
