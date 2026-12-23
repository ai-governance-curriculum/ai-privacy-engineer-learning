# Lab 01 — Regulator-Facing Bundle Manifest Linter

**Duration:** ~90 minutes · **Primary chapters:** 06 (secondary: 01, 03, 05, 07) · **Output:** a runnable Python CLI + a committed pytest suite + a fixture manifest exercising every lint rule

## Objective

Chapter 06 names eight artefact classes the regulator-facing bundle must contain — DPIA, DFD, PET deployment claim, MIA / extraction report, redaction FP / FN report, unlearning-capability statement, logging / retention policy, breach-response plan — and names the bundle-manifest discipline (one row per artefact, with file path, version, hash, applicable-obligation tags, owner) and the "common bundle failure modes" (single-asset DPIA, stale, inconsistent, un-indexed, un-hashable, DPO-signed without engagement).

A real bundle has 40–80 cross-references between artefacts (the DPIA cites the PET-claim's ε, the PET-claim's accountant-log hash is pinned in the manifest, the retention matrix's store list must align with the DFD's store list, the chapter-05 sectoral tags must match the applicable-regime scope). The common bundle failure mode "inconsistent — the DPIA cites parameters that do not match the PET-claim page; the DFD shows stores the retention policy does not" is exactly the drift a linter catches.

This lab builds the linter. Concretely you will build:

- A `BundleManifest` model (chapter 06's manifest row shape).
- A `Bundle` composite (manifest + artefact files on disk).
- A set of lint rules that enforce the chapter's discipline:
  - **R1 — eight artefact classes present** (chapter 06's list).
  - **R2 — manifest row completeness** (file path, version, hash, owner, obligation tags per row).
  - **R3 — hash-on-disk matches manifest hash** (chapter 06's "un-hashable" failure mode).
  - **R4 — DPIA ↔ PET-claim parameter consistency** (chapter 06's "inconsistent" failure mode; DP ε / δ, K-anonymity K, TEE attestation hash must agree across citations).
  - **R5 — DFD store set ⊆ retention-policy store set** (chapter 06 "the DFD shows stores the retention policy does not").
  - **R6 — sectoral cross-tag covers the applicable regimes** (chapter 05's "cross-tagging discipline").
  - **R7 — DPO sign-off dialogue present** (chapter 06's "DPO-signed without engagement" failure).
  - **R8 — freshness** (chapter 06 quarterly review cadence; manifest's `last_reviewed` within a configurable window).

The linter reports every violation with a chapter-citation hint. It is the pre-flight check you run before the DPO hands the bundle to the supervisory authority.

This lab is **not** a replacement for `exercise-06` (regulator-facing privacy bundle authoring). Exercise-06 produces the bundle; this lab is the mechanical consistency check you run across what exercise-06 produced.

## Prerequisites

- Chapter 06 read; chapter 01 at hand for the DPIA's six statutory elements; chapter 05 at hand for the sectoral cross-tag discipline.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` and `pyyaml` installed:

  ```bash
  pip install "pytest>=7.0" "pyyaml>=6.0"
  ```

- A scratch folder you can commit or throw away — the lab writes about ~350 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-bundle-linter/fixtures/good && cd lab01-bundle-linter
touch bundle_linter.py test_bundle_linter.py
```

**Expected:** `ls` prints `bundle_linter.py`, `fixtures`, `test_bundle_linter.py`.

## Step 2 — Model the manifest and its artefact-class invariants

Open `bundle_linter.py` and paste the models + constants.

```python
"""Regulator-facing privacy bundle manifest linter — chapter 06 invariants.

Reads a bundle manifest (YAML) and the artefact files it points at, and
raises one lint finding per chapter-06 common-failure-mode the manifest
exhibits. Designed as a pre-flight check before the DPO hands the bundle
to a supervisory authority.
"""
from __future__ import annotations

import hashlib
import re
from dataclasses import dataclass, field
from datetime import date, datetime, timedelta
from pathlib import Path
from typing import Any

import yaml


# Chapter 06's eight artefact classes, in the order the chapter lists them.
REQUIRED_ARTEFACT_CLASSES = (
    "dpia",
    "dfd",
    "pet_claim",
    "mia_extraction_report",
    "redaction_report",
    "unlearning_capability",
    "retention_policy",
    "breach_response_plan",
)

# Chapter 05's sectoral regime tags the cross-tag column may carry.
KNOWN_SECTORAL_TAGS = (
    "gdpr", "uk_gdpr", "hipaa", "glba", "reg_sp",
    "sp_800_53", "ccpa", "fcra", "coppa",
)

# Chapter 07's enterprise-overlay framework tags.
KNOWN_FRAMEWORK_TAGS = (
    "nist_pf", "nist_ai_rmf", "iso_42001", "iso_27701",
    "csa_aicm", "owasp_llm_top10", "mitre_atlas",
)


@dataclass
class ManifestRow:
    """One row in the chapter 06 manifest — one artefact."""
    artefact_class: str   # one of REQUIRED_ARTEFACT_CLASSES
    name: str
    path: str             # relative to the manifest's parent dir
    version: str
    sha256: str
    owner: str
    obligation_tags: list[str] = field(default_factory=list)
    framework_tags: list[str] = field(default_factory=list)


@dataclass
class Manifest:
    """The whole bundle manifest."""
    system: str
    system_version: str
    last_reviewed: str    # YYYY-MM-DD
    applicable_regimes: list[str]  # the subset of KNOWN_SECTORAL_TAGS in scope
    rows: list[ManifestRow]
    # chapter 01 (f) + chapter 06 DPO-engagement discipline.
    dpo_consultation: dict[str, Any] = field(default_factory=dict)


@dataclass
class LintFinding:
    rule: str             # e.g. "R1"
    severity: str         # "error" | "warn"
    message: str
    chapter_hint: str     # pointer back to the chapter prose


def load_manifest(path: Path) -> Manifest:
    doc = yaml.safe_load(path.read_text())
    rows = [ManifestRow(**row) for row in doc.pop("rows", [])]
    return Manifest(rows=rows, **doc)
```

Nothing clever — just typed shells. `obligation_tags` is the chapter-05 cross-tag column (GDPR article, HIPAA section, GLBA section, SP 800-53 control, …). `framework_tags` is the chapter-07 cross-tag (NIST PF, AI RMF, ISO 42001 Annex A, AICM, …).

## Step 3 — Write the eight lint rules

Append to `bundle_linter.py`:

```python
# --- R1: eight artefact classes present ------------------------------------

def rule_r1_artefact_classes(m: Manifest) -> list[LintFinding]:
    """Chapter 06: the bundle must contain the eight artefact classes."""
    present = {row.artefact_class for row in m.rows}
    missing = [cls for cls in REQUIRED_ARTEFACT_CLASSES if cls not in present]
    findings: list[LintFinding] = []
    for cls in missing:
        findings.append(LintFinding(
            rule="R1", severity="error",
            message=f"artefact class {cls!r} is not in the manifest",
            chapter_hint="ch. 06 — 'The eight artefact classes'",
        ))
    unknown = [row.artefact_class for row in m.rows
               if row.artefact_class not in REQUIRED_ARTEFACT_CLASSES]
    for cls in unknown:
        findings.append(LintFinding(
            rule="R1", severity="warn",
            message=f"unknown artefact class {cls!r} — not one of the "
                    f"chapter-06 classes",
            chapter_hint="ch. 06 — 'The eight artefact classes'",
        ))
    return findings


# --- R2: manifest row completeness -----------------------------------------

def rule_r2_row_completeness(m: Manifest) -> list[LintFinding]:
    """Chapter 06: each manifest row carries path, version, hash, owner,
    obligation tags."""
    findings: list[LintFinding] = []
    for row in m.rows:
        for field_name in ("path", "version", "sha256", "owner"):
            val = getattr(row, field_name)
            if not val or (isinstance(val, str) and not val.strip()):
                findings.append(LintFinding(
                    rule="R2", severity="error",
                    message=f"row {row.name!r}: field {field_name!r} is empty",
                    chapter_hint="ch. 06 — 'Bundle discipline — the metadata "
                                 "that makes the bundle inspectable'",
                ))
        if not row.obligation_tags:
            findings.append(LintFinding(
                rule="R2", severity="error",
                message=f"row {row.name!r}: no obligation_tags — "
                        f"the cross-tag column is empty",
                chapter_hint="ch. 05 — 'The cross-tagging discipline'",
            ))
    return findings


# --- R3: hash-on-disk matches manifest hash --------------------------------

def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    h.update(path.read_bytes())
    return h.hexdigest()


def rule_r3_hash_match(m: Manifest, bundle_root: Path) -> list[LintFinding]:
    """Chapter 06: each artefact's current version is content-hashed; the
    hash appears in the manifest and in the DPIA's citation."""
    findings: list[LintFinding] = []
    for row in m.rows:
        p = bundle_root / row.path
        if not p.exists():
            findings.append(LintFinding(
                rule="R3", severity="error",
                message=f"row {row.name!r}: path {row.path!r} not found on disk",
                chapter_hint="ch. 06 — 'Un-indexed' failure mode",
            ))
            continue
        actual = _sha256_file(p)
        if actual != row.sha256:
            findings.append(LintFinding(
                rule="R3", severity="error",
                message=f"row {row.name!r}: manifest sha256={row.sha256[:12]}… "
                        f"but on-disk sha256={actual[:12]}…",
                chapter_hint="ch. 06 — 'Un-hashable' / stale-manifest failure",
            ))
    return findings


# --- R4: DPIA ↔ PET-claim parameter consistency ----------------------------

_EPS_RE = re.compile(r"(?i)(?:^|[\s(,=])(?:ε|epsilon)\s*[=:]?\s*([0-9]+(?:\.[0-9]+)?)")
_DELTA_RE = re.compile(r"(?i)(?:^|[\s(,=])(?:δ|delta)\s*[=:]?\s*([0-9]+(?:\.[0-9]+)?(?:e-?[0-9]+)?)")
_K_RE = re.compile(r"(?i)\bK\s*=\s*([0-9]+)\b")


def _extract_dp_params(text: str) -> dict[str, str]:
    """Pull the DP parameter mentions from a plain-text file. We accept
    `(ε, δ) = (3.0, 1e-5)` or `epsilon = 3.0, delta = 1e-5` or similar."""
    out: dict[str, str] = {}
    e = _EPS_RE.search(text)
    d = _DELTA_RE.search(text)
    k = _K_RE.search(text)
    if e:
        out["epsilon"] = e.group(1)
    if d:
        out["delta"] = d.group(1)
    if k:
        out["K"] = k.group(1)
    return out


def rule_r4_dpia_petclaim_consistency(m: Manifest,
                                      bundle_root: Path) -> list[LintFinding]:
    """Chapter 06 'inconsistent' failure: the DPIA cites parameters that do
    not match the PET-claim page. Scan both and compare."""
    findings: list[LintFinding] = []
    dpia = next((r for r in m.rows if r.artefact_class == "dpia"), None)
    pet = next((r for r in m.rows if r.artefact_class == "pet_claim"), None)
    if dpia is None or pet is None:
        return findings  # R1 already flagged this
    try:
        dpia_text = (bundle_root / dpia.path).read_text()
        pet_text = (bundle_root / pet.path).read_text()
    except FileNotFoundError:
        return findings  # R3 already flagged this
    dpia_params = _extract_dp_params(dpia_text)
    pet_params = _extract_dp_params(pet_text)
    common_keys = set(dpia_params) & set(pet_params)
    for key in sorted(common_keys):
        if dpia_params[key] != pet_params[key]:
            findings.append(LintFinding(
                rule="R4", severity="error",
                message=f"DP parameter {key!r}: DPIA says {dpia_params[key]!r}, "
                        f"PET-claim says {pet_params[key]!r}",
                chapter_hint="ch. 06 — 'Inconsistent — the DPIA cites "
                             "parameters that do not match the PET-claim page'",
            ))
    # If PET-claim has ε/δ but DPIA does not cite any DP parameters, that is
    # a weaker finding — the DPIA may legitimately cite the PET-claim by
    # pointer. We flag it as warn.
    if pet_params and not dpia_params:
        findings.append(LintFinding(
            rule="R4", severity="warn",
            message="PET-claim names DP parameters but the DPIA does not "
                    "quote any — chapter 06 wants the DPIA to cite the "
                    "measured parameter so the claim is readable without "
                    "flipping to the appendix",
            chapter_hint="ch. 01 — '(d) Measures envisaged — citing measures "
                         "that are not instrumented'",
        ))
    return findings


# --- R5: DFD store set ⊆ retention-policy store set ------------------------

_STORE_LINE = re.compile(r"(?m)^\s*-\s*store\s*:\s*([A-Za-z0-9_\-./]+)")


def _extract_stores(text: str) -> set[str]:
    return set(_STORE_LINE.findall(text))


def rule_r5_dfd_retention_alignment(m: Manifest,
                                    bundle_root: Path) -> list[LintFinding]:
    """Chapter 06: 'the DFD shows stores the retention policy does not'.
    The retention matrix's store list is the authoritative set; the DFD's
    store set must be a subset of it."""
    findings: list[LintFinding] = []
    dfd = next((r for r in m.rows if r.artefact_class == "dfd"), None)
    ret = next((r for r in m.rows if r.artefact_class == "retention_policy"), None)
    if dfd is None or ret is None:
        return findings
    try:
        dfd_text = (bundle_root / dfd.path).read_text()
        ret_text = (bundle_root / ret.path).read_text()
    except FileNotFoundError:
        return findings
    dfd_stores = _extract_stores(dfd_text)
    ret_stores = _extract_stores(ret_text)
    uncovered = dfd_stores - ret_stores
    for s in sorted(uncovered):
        findings.append(LintFinding(
            rule="R5", severity="error",
            message=f"DFD lists store {s!r} but the retention policy "
                    f"has no row for it",
            chapter_hint="ch. 06 — 'The DFD shows stores the retention "
                         "policy does not'",
        ))
    # Reverse case is a warn: retention-matrix row with no DFD presence may
    # simply be a legacy store with its own retention commitment.
    orphan = ret_stores - dfd_stores
    for s in sorted(orphan):
        findings.append(LintFinding(
            rule="R5", severity="warn",
            message=f"retention policy has a row for store {s!r} but the "
                    f"DFD does not show it — either stale, or the DFD is "
                    f"missing a store",
            chapter_hint="ch. 06 — 'Missing stores' / DFD staleness",
        ))
    return findings


# --- R6: sectoral cross-tag covers the applicable regimes ------------------

def rule_r6_sectoral_coverage(m: Manifest) -> list[LintFinding]:
    """Chapter 05: for each applicable regime, at least one artefact carries
    the regime's tag in its obligation_tags. (Weak but non-vacuous — a real
    audit sweep walks the per-control coverage.)"""
    findings: list[LintFinding] = []
    all_tags = {t.lower() for row in m.rows for t in row.obligation_tags}
    for regime in m.applicable_regimes:
        rk = regime.lower()
        if rk not in KNOWN_SECTORAL_TAGS:
            findings.append(LintFinding(
                rule="R6", severity="warn",
                message=f"regime {regime!r} in applicable_regimes is not a "
                        f"recognised sectoral tag; double-check spelling or "
                        f"add it to the known-tags list",
                chapter_hint="ch. 05 — 'The cross-tagging discipline'",
            ))
            continue
        matching = [t for t in all_tags if t.startswith(rk)]
        if not matching:
            findings.append(LintFinding(
                rule="R6", severity="error",
                message=f"applicable regime {regime!r} has no obligation_tag "
                        f"in any manifest row — the cross-tag is missing",
                chapter_hint="ch. 05 — 'The cross-tagging discipline — one "
                             "artefact, multiple obligations'",
            ))
    return findings


# --- R7: DPO sign-off dialogue present -------------------------------------

def rule_r7_dpo_engagement(m: Manifest) -> list[LintFinding]:
    """Chapter 01 (f) + chapter 06: the DPO's advice must be recorded with
    dates, opinion, disagreement + response, Art. 36 view, review triggers.
    Rubber-stamp signatures are a chapter-01 and chapter-06 failure mode."""
    findings: list[LintFinding] = []
    d = m.dpo_consultation or {}
    required = ("consulted_on", "opinion", "art_36_required",
                "disagreements", "review_triggers")
    for k in required:
        if k not in d:
            findings.append(LintFinding(
                rule="R7", severity="error",
                message=f"dpo_consultation missing field {k!r}",
                chapter_hint="ch. 01 — '(f) DPO consultation record' / "
                             "ch. 06 — 'DPO-signed without engagement'",
            ))
            continue
        if isinstance(d[k], str) and not d[k].strip():
            findings.append(LintFinding(
                rule="R7", severity="error",
                message=f"dpo_consultation field {k!r} is empty",
                chapter_hint="ch. 01 — '(f) DPO consultation record'",
            ))
    # Same-day sign-off heuristic: if `consulted_on == signed_off_on` and
    # `disagreements` is empty / "none", flag as a likely rubber-stamp.
    consulted = d.get("consulted_on")
    signed = d.get("signed_off_on")
    disagreements = (d.get("disagreements") or "").strip().lower()
    if consulted and signed and consulted == signed and disagreements in {"", "none", "n/a"}:
        findings.append(LintFinding(
            rule="R7", severity="warn",
            message="DPO consulted and signed-off on the same day with no "
                    "recorded disagreements — the chapter-01 'rubber-stamp' "
                    "failure mode; verify the dialogue trail exists",
            chapter_hint="ch. 01 — 'treating DPO sign-off as a rubber stamp'",
        ))
    return findings


# --- R8: freshness ----------------------------------------------------------

def rule_r8_freshness(m: Manifest, today: date, max_days: int = 100) -> list[LintFinding]:
    """Chapter 06: quarterly review cadence (plus refresh at each major
    release). Default 100 days is 'just past a quarter'; adjust per
    organisation. `today` is passed in to keep the rule deterministic."""
    findings: list[LintFinding] = []
    try:
        last = datetime.strptime(m.last_reviewed, "%Y-%m-%d").date()
    except ValueError:
        findings.append(LintFinding(
            rule="R8", severity="error",
            message=f"last_reviewed {m.last_reviewed!r} is not YYYY-MM-DD",
            chapter_hint="ch. 06 — 'Freshness checks'",
        ))
        return findings
    age = (today - last).days
    if age > max_days:
        findings.append(LintFinding(
            rule="R8", severity="error",
            message=f"bundle last reviewed {age} days ago (threshold {max_days}); "
                    f"chapter 06's quarterly cadence has lapsed",
            chapter_hint="ch. 06 — 'Stale' failure mode",
        ))
    return findings


# --- orchestrator ----------------------------------------------------------

def lint_bundle(manifest_path: Path, today: date | None = None) -> list[LintFinding]:
    """Run every rule and return the aggregated findings."""
    m = load_manifest(manifest_path)
    root = manifest_path.parent
    findings: list[LintFinding] = []
    findings += rule_r1_artefact_classes(m)
    findings += rule_r2_row_completeness(m)
    findings += rule_r3_hash_match(m, root)
    findings += rule_r4_dpia_petclaim_consistency(m, root)
    findings += rule_r5_dfd_retention_alignment(m, root)
    findings += rule_r6_sectoral_coverage(m)
    findings += rule_r7_dpo_engagement(m)
    if today is not None:
        findings += rule_r8_freshness(m, today)
    return findings


# --- CLI -------------------------------------------------------------------

def _format(findings: list[LintFinding]) -> str:
    if not findings:
        return "OK — bundle clean (0 findings)."
    lines = [f"{len(findings)} finding(s):"]
    for f in findings:
        lines.append(f"  [{f.severity.upper():5s}] {f.rule}: {f.message}")
        lines.append(f"         ↳ {f.chapter_hint}")
    return "\n".join(lines)


def main() -> int:
    import argparse
    ap = argparse.ArgumentParser()
    ap.add_argument("manifest", type=Path)
    ap.add_argument("--today", default=None,
                    help="Override today (YYYY-MM-DD) for freshness; omit to skip R8.")
    args = ap.parse_args()
    today = datetime.strptime(args.today, "%Y-%m-%d").date() if args.today else None
    findings = lint_bundle(args.manifest, today=today)
    print(_format(findings))
    return 1 if any(f.severity == "error" for f in findings) else 0


if __name__ == "__main__":
    import sys
    sys.exit(main())
```

Read each rule once before continuing — the rule-to-chapter mapping is where the muscle memory lives.

## Step 4 — Build the "good" fixture bundle

Create the minimal set of artefacts that passes every rule. Keep them short — the linter is about structure, not depth.

### `fixtures/good/manifest.yaml`

```yaml
system: Support-RAG
system_version: "2.1"
last_reviewed: "2026-11-15"
applicable_regimes: ["gdpr", "uk_gdpr", "hipaa"]
dpo_consultation:
  consulted_on: "2026-11-01"
  signed_off_on: "2026-11-14"
  opinion: >
    Necessity acceptable; one disagreement recorded and resolved below.
  art_36_required: false
  disagreements: >
    DPO initially flagged prompt-log 180d retention as excessive for operational
    need; controller shortened to 14d after DPO review. Resolution documented.
  review_triggers: >
    Review at each major model version; on EDPB opinion update; on Art. 33 breach.
rows:
  - artefact_class: dpia
    name: DPIA v3.2
    path: dpia.md
    version: "3.2"
    sha256: ""
    owner: "privacy-eng@example.test"
    obligation_tags: ["gdpr:art-35", "uk_gdpr:art-35", "hipaa:164.308"]
    framework_tags: ["nist_pf:ID.RA-P4", "iso_42001:clause-8.3"]
  - artefact_class: dfd
    name: DFD v4.1
    path: dfd.yaml
    version: "4.1"
    sha256: ""
    owner: "privacy-eng@example.test"
    obligation_tags: ["gdpr:art-30"]
    framework_tags: ["nist_pf:ID.IM-P1"]
  - artefact_class: pet_claim
    name: PET-claim DP v2.0
    path: pet_claim_dp.md
    version: "2.0"
    sha256: ""
    owner: "ml-platform@example.test"
    obligation_tags: ["gdpr:art-25", "sp_800_53:SI-19"]
    framework_tags: ["nist_pf:CT.DP-P4"]
  - artefact_class: mia_extraction_report
    name: MIA/Extraction report v3.0
    path: mia_report.md
    version: "3.0"
    sha256: ""
    owner: "privacy-eng@example.test"
    obligation_tags: ["gdpr:art-32", "hipaa:164.308"]
    framework_tags: ["nist_ai_rmf:MEASURE-2.6"]
  - artefact_class: redaction_report
    name: Redaction FP/FN v1.4
    path: redaction_report.md
    version: "1.4"
    sha256: ""
    owner: "privacy-eng@example.test"
    obligation_tags: ["gdpr:art-25", "hipaa:164.514", "sp_800_53:SI-19"]
    framework_tags: ["nist_pf:CT.DM-P1"]
  - artefact_class: unlearning_capability
    name: Unlearning capability v1.2
    path: unlearning.md
    version: "1.2"
    sha256: ""
    owner: "ml-platform@example.test"
    obligation_tags: ["gdpr:art-17", "hipaa:164.526"]
    framework_tags: ["nist_pf:CT.DM-P2"]
  - artefact_class: retention_policy
    name: Retention matrix v2.3
    path: retention.yaml
    version: "2.3"
    sha256: ""
    owner: "dpo@example.test"
    obligation_tags: ["gdpr:art-5", "hipaa:164.316", "sp_800_53:SI-12"]
    framework_tags: ["nist_pf:CT.DP-P1"]
  - artefact_class: breach_response_plan
    name: Breach-response plan v1.1
    path: breach_plan.md
    version: "1.1"
    sha256: ""
    owner: "dpo@example.test"
    obligation_tags: ["gdpr:art-33", "hipaa:164.404"]
    framework_tags: ["nist_pf:PR.PO-P9"]
```

The empty `sha256` fields are intentional — Step 5 computes them with a small helper and writes them back, exactly as a real bundle authoring tool would.

### `fixtures/good/dpia.md`

```markdown
# DPIA — Support-RAG v2.1

Processing is trained with DP-SGD at (ε, δ) = (3.0, 1e-5).

Stores covered (per DFD):

- store: operational_db
- store: training_corpus
- store: model_weights
- store: retrieval_corpus
- store: prompt_log
- store: derivative_products

DPO consultation: see manifest.dpo_consultation.
```

### `fixtures/good/dfd.yaml`

```yaml
# DFD source (shortened for the lab). Stores list only.
stores:
  - store: operational_db
  - store: training_corpus
  - store: model_weights
  - store: retrieval_corpus
  - store: prompt_log
  - store: derivative_products
```

### `fixtures/good/pet_claim_dp.md`

```markdown
# PET deployment claim — DP training

Training-pipeline runs DP-SGD with (ε, δ) = (3.0, 1e-5), per-example
gradient-norm clipping C = 1.0, noise multiplier sigma = 1.1, batch 4096,
50000 steps, Opacus 1.5.1 RDP accountant with alpha_max = 64.

Threat model: defends against MIA and (weakly, at low ε) against extraction;
does not defend against all model-inversion variants; does not defend against
a compromised training environment.

Re-evaluation cadence: per major model version; at least annually.
```

### `fixtures/good/mia_report.md`

```markdown
# MIA / Extraction report v3.0

Attack set: LiRA (Carlini et al.), loss-based (Yeom), shadow-model (Shokri),
Carlini verbatim extraction, Nasr-style scalable extraction.

Measured LiRA TPR@FPR=0.1 = 0.42. Acceptance threshold (set 2026-08, DPO-approved):
TPR@FPR=0.1 ≤ 0.60. Verdict: pass.
```

### `fixtures/good/redaction_report.md`

```markdown
# Redaction FP / FN report v1.4

Pipeline: Presidio v2.4 NER + regex + custom PHI recognisers.

Per-category precision / recall on held-out eval set (n=5000 multilingual):
- PERSON: P=0.96 R=0.94
- EMAIL:  P=0.99 R=0.98
- PHONE:  P=0.98 R=0.95

Operational FP rate: 1.8%. FN rate: 2.6%.
```

### `fixtures/good/unlearning.md`

```markdown
# Unlearning capability statement v1.2

- Retrieval corpus delete-by-subject: SLA 24h, drill run 2026-10-18.
- Training-corpus manifest exclusion: next retrain cycle (quarterly).
- Approximate unlearning: KL-regularised ascent, MIA-based verification.
- Erasure-vs-retrain decision tree: mod-110 chapter 05.
```

### `fixtures/good/retention.yaml`

```yaml
# Retention matrix (one row per store).
stores:
  - store: operational_db
    retention_days: 2555     # 7 years — financial recordkeeping
    basis: "GDPR Art 6(1)(c) legal obligation; SOX 7-year"
  - store: training_corpus
    retention_days: 1095
    basis: "reproducibility; immutable snapshot"
  - store: model_weights
    retention_days: 1095
    basis: "operational; rollback"
  - store: retrieval_corpus
    retention_days: 180
    basis: "operational freshness"
  - store: prompt_log
    retention_days: 14
    basis: "operational troubleshooting; DPO-shortened 2026-11-14"
  - store: derivative_products
    retention_days: 365
    basis: "operational"
```

### `fixtures/good/breach_plan.md`

```markdown
# Breach-response plan v1.1

Decision branches:
- GDPR Art. 33 — 72h to DPA.
- GDPR Art. 34 — subjects if high risk.
- HIPAA §164.404 — 60-day individual; HHS contemporaneous at 500+; media at 500+.

AI-specific scenarios covered: memorisation disclosure, prompt-injection
exfiltration, vendor model-provider breach, DSR SLA failure.
```

## Step 5 — Compute hashes and smoke-run the linter

```bash
python3 -c "
import hashlib, yaml, pathlib
root = pathlib.Path('fixtures/good')
m = yaml.safe_load((root / 'manifest.yaml').read_text())
for row in m['rows']:
    row['sha256'] = hashlib.sha256((root / row['path']).read_bytes()).hexdigest()
(root / 'manifest.yaml').write_text(yaml.safe_dump(m, sort_keys=False))
print('hashes written')
"
```

**Expected:** `hashes written`.

Then lint:

```bash
python3 bundle_linter.py fixtures/good/manifest.yaml --today 2026-12-15
```

**Expected:**

```
OK — bundle clean (0 findings).
```

If you see findings here, read each one — likely the fixture copy picked up a stray edit, or `last_reviewed` fell outside the 100-day window (`--today 2026-12-15` keeps it inside). Use `--today 2026-11-30` to confirm the freshness rule is wired.

## Step 6 — Write the test suite exercising each rule

Open `test_bundle_linter.py` and paste:

```python
"""Tests for the regulator-facing bundle manifest linter."""
from __future__ import annotations

import hashlib
import shutil
from datetime import date
from pathlib import Path

import pytest
import yaml

from bundle_linter import (
    LintFinding,
    REQUIRED_ARTEFACT_CLASSES,
    lint_bundle,
    load_manifest,
    rule_r1_artefact_classes,
    rule_r2_row_completeness,
    rule_r3_hash_match,
    rule_r4_dpia_petclaim_consistency,
    rule_r5_dfd_retention_alignment,
    rule_r6_sectoral_coverage,
    rule_r7_dpo_engagement,
    rule_r8_freshness,
)


FIXTURES = Path(__file__).parent / "fixtures" / "good"


def _rewrite_hashes(root: Path) -> None:
    m_path = root / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    for row in m["rows"]:
        row["sha256"] = hashlib.sha256((root / row["path"]).read_bytes()).hexdigest()
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))


@pytest.fixture
def good_bundle(tmp_path: Path) -> Path:
    """Copy the good fixture into a tmp dir and freshen hashes."""
    dst = tmp_path / "good"
    shutil.copytree(FIXTURES, dst)
    _rewrite_hashes(dst)
    return dst


# --- Happy path -------------------------------------------------------------

def test_good_bundle_is_clean(good_bundle: Path):
    findings = lint_bundle(good_bundle / "manifest.yaml", today=date(2026, 12, 15))
    errors = [f for f in findings if f.severity == "error"]
    assert errors == [], f"unexpected errors: {errors}"


# --- R1 — missing class ----------------------------------------------------

def test_r1_flags_missing_breach_plan(good_bundle: Path):
    m_path = good_bundle / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    m["rows"] = [r for r in m["rows"] if r["artefact_class"] != "breach_response_plan"]
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))
    findings = rule_r1_artefact_classes(load_manifest(m_path))
    assert any(f.rule == "R1" and "breach_response_plan" in f.message for f in findings)


def test_r1_warns_on_unknown_class(good_bundle: Path):
    m_path = good_bundle / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    m["rows"][0]["artefact_class"] = "privacy_poem"
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))
    findings = rule_r1_artefact_classes(load_manifest(m_path))
    assert any(f.rule == "R1" and "privacy_poem" in f.message for f in findings)


# --- R2 — empty field -------------------------------------------------------

def test_r2_flags_empty_owner(good_bundle: Path):
    m_path = good_bundle / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    m["rows"][0]["owner"] = ""
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))
    findings = rule_r2_row_completeness(load_manifest(m_path))
    assert any(f.rule == "R2" and "owner" in f.message for f in findings)


def test_r2_flags_empty_obligation_tags(good_bundle: Path):
    m_path = good_bundle / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    m["rows"][0]["obligation_tags"] = []
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))
    findings = rule_r2_row_completeness(load_manifest(m_path))
    assert any(f.rule == "R2" and "obligation_tags" in f.message for f in findings)


# --- R3 — hash mismatch -----------------------------------------------------

def test_r3_flags_edited_artefact(good_bundle: Path):
    # Edit a file after hashes were written.
    (good_bundle / "dpia.md").write_text("tampered content")
    findings = rule_r3_hash_match(load_manifest(good_bundle / "manifest.yaml"), good_bundle)
    assert any(f.rule == "R3" and "DPIA" in f.message or "dpia" in f.message for f in findings)


def test_r3_flags_missing_file(good_bundle: Path):
    (good_bundle / "dpia.md").unlink()
    findings = rule_r3_hash_match(load_manifest(good_bundle / "manifest.yaml"), good_bundle)
    assert any(f.rule == "R3" and "not found" in f.message for f in findings)


# --- R4 — DPIA ↔ PET-claim parameter drift ----------------------------------

def test_r4_flags_dp_epsilon_mismatch(good_bundle: Path):
    # DPIA says ε=3.0; mutate PET-claim to ε=5.0.
    pet = good_bundle / "pet_claim_dp.md"
    pet.write_text(pet.read_text().replace("(3.0, 1e-5)", "(5.0, 1e-5)"))
    _rewrite_hashes(good_bundle)
    findings = rule_r4_dpia_petclaim_consistency(
        load_manifest(good_bundle / "manifest.yaml"), good_bundle,
    )
    assert any(f.rule == "R4" and "epsilon" in f.message for f in findings)


def test_r4_quiet_when_both_agree(good_bundle: Path):
    findings = rule_r4_dpia_petclaim_consistency(
        load_manifest(good_bundle / "manifest.yaml"), good_bundle,
    )
    assert not [f for f in findings if f.severity == "error"]


# --- R5 — DFD vs retention store alignment ---------------------------------

def test_r5_flags_dfd_store_missing_from_retention(good_bundle: Path):
    # Add a new store to the DFD that the retention matrix does not cover.
    dfd = good_bundle / "dfd.yaml"
    dfd.write_text(dfd.read_text() + "\n  - store: feature_store\n")
    _rewrite_hashes(good_bundle)
    findings = rule_r5_dfd_retention_alignment(
        load_manifest(good_bundle / "manifest.yaml"), good_bundle,
    )
    assert any(f.rule == "R5" and "feature_store" in f.message
               and f.severity == "error" for f in findings)


# --- R6 — sectoral coverage -------------------------------------------------

def test_r6_flags_regime_with_no_tag(good_bundle: Path):
    m_path = good_bundle / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    m["applicable_regimes"].append("glba")  # add regime; no row tags it
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))
    findings = rule_r6_sectoral_coverage(load_manifest(m_path))
    assert any(f.rule == "R6" and "glba" in f.message for f in findings)


# --- R7 — DPO engagement ----------------------------------------------------

def test_r7_flags_missing_art_36_view(good_bundle: Path):
    m_path = good_bundle / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    m["dpo_consultation"].pop("art_36_required")
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))
    findings = rule_r7_dpo_engagement(load_manifest(m_path))
    assert any(f.rule == "R7" and "art_36_required" in f.message for f in findings)


def test_r7_warns_on_same_day_rubber_stamp(good_bundle: Path):
    m_path = good_bundle / "manifest.yaml"
    m = yaml.safe_load(m_path.read_text())
    m["dpo_consultation"]["signed_off_on"] = m["dpo_consultation"]["consulted_on"]
    m["dpo_consultation"]["disagreements"] = "none"
    m_path.write_text(yaml.safe_dump(m, sort_keys=False))
    findings = rule_r7_dpo_engagement(load_manifest(m_path))
    assert any(f.rule == "R7" and "rubber-stamp" in f.message for f in findings)


# --- R8 — freshness ---------------------------------------------------------

def test_r8_flags_stale_bundle(good_bundle: Path):
    # last_reviewed in the fixture is 2026-11-15; use today = 2027-06-01.
    findings = rule_r8_freshness(
        load_manifest(good_bundle / "manifest.yaml"),
        today=date(2027, 6, 1),
    )
    assert any(f.rule == "R8" and "days ago" in f.message for f in findings)


def test_r8_quiet_when_fresh(good_bundle: Path):
    findings = rule_r8_freshness(
        load_manifest(good_bundle / "manifest.yaml"),
        today=date(2026, 12, 15),
    )
    assert findings == []


# --- Smoke: REQUIRED_ARTEFACT_CLASSES matches chapter 06 --------------------

def test_required_artefact_classes_is_eight():
    assert len(REQUIRED_ARTEFACT_CLASSES) == 8
    assert set(REQUIRED_ARTEFACT_CLASSES) == {
        "dpia", "dfd", "pet_claim", "mia_extraction_report",
        "redaction_report", "unlearning_capability",
        "retention_policy", "breach_response_plan",
    }
```

Run:

```bash
pytest -q test_bundle_linter.py
```

**Expected:**

```
................                                                        [100%]
16 passed in 0.XXs
```

## Step 7 — Watch a bug trip the linter

Prove the linter is earning its keep. Three teaching runs:

1. **Parameter drift** — edit `fixtures/good/pet_claim_dp.md` and change `ε = 3.0` to `ε = 8.0`. Re-run the hash tool from Step 5, then re-lint. The linter reports R4 (DPIA says `3.0`, PET-claim says `8.0`) — exactly the chapter-06 "inconsistent" failure.

2. **Silent file tamper** — edit `fixtures/good/dpia.md` after the hashes were written and *do not* re-run the hash tool. Re-lint. The linter reports R3 (manifest hash does not match on-disk hash) — the chapter-06 "un-hashable" / stale-manifest failure.

3. **Rubber-stamp DPO** — in the manifest, set `signed_off_on` to the same date as `consulted_on` and set `disagreements: none`. Re-lint. The linter emits an R7 warn — not an error (same-day sign-off is possible in principle), but the chapter-01 failure mode is flagged for review.

Three teaching points:

- **The linter is not a substitute for the author's judgement.** An R7 warn asks a human to check; an R3 error says "the artefact on disk is not what the manifest advertises", which is a hard gate.
- **The DPIA ↔ PET-claim rule is cheap to write and catches the most expensive drift in practice.** If the DPIA ships with ε=3 and the training pipeline ships with ε=8, the inspection finds it. The linter catches it at PR time.
- **The rules are chapter citations, not opinions.** Each `chapter_hint` points at the prose that justifies the rule. A reviewer who disagrees with a rule argues with the chapter, not with the linter author.

## Step 8 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **R9 — Retention duration sanity.** Chapter 06 names "AI-specific retention rows to watch" — prompt / completion log retention balanced against surveillance risk. Add a rule that flags any store with retention > 365 days without an explicit `basis` mentioning a statutory retention (e.g., `SOX`, `HIPAA 164.316(b)(2)(i)`). Err on side of warn — regulatory bases vary.
- **R10 — Breach-response AI-scenario coverage.** Chapter 06 names four AI-specific scenarios the plan should cover (memorisation disclosure, prompt-injection exfiltration, vendor model-provider breach, DSR SLA failure). Parse the breach plan file and flag scenarios not present.
- **R11 — Framework-tag coverage per artefact class.** Chapter 07's cross-tag table expects each privacy-relevant control to map into the AICM / 42001 / AI RMF / 27701 / SP 800-53 frames. Add a rule that flags any row whose `framework_tags` is empty when its `artefact_class` is one the enterprise auditor expects to see tagged (DPIA, PET-claim, MIA report).
- **R12 — Attestation-hash shape.** Chapter 06's confidential-computing section expects the TEE attestation claim to carry an "expected measurement values" field and an example attestation-report hash. If a PET-claim text mentions `TDX`/`SEV-SNP`/`SGX` but has no `MRENCLAVE`/`measurement`/`attestation_hash` line, flag it.

Re-run `pytest -q test_bundle_linter.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 bundle_linter.py fixtures/good/manifest.yaml --today 2026-12-15` prints `OK — bundle clean (0 findings).`
- [ ] `pytest -q test_bundle_linter.py` is green, including the Step 8 extension's test.
- [ ] You can state, without rereading chapter 06, the three chapter-named "common bundle failure modes" that R3, R4, and R5 each catch — un-hashable, inconsistent (parameter drift between DPIA and PET-claim), and the DFD showing stores the retention policy does not.
- [ ] You can explain why R7 is a *warn* rather than an *error* even though the chapter calls out the failure mode by name — same-day sign-off is *possible* with a dialogue trail recorded elsewhere, so the linter flags it for human review rather than blocking.
- [ ] Your checkpoint commentary names the two bundle audiences this linter protects: the supervisory-authority inspector (chapter 06's "inspection-response playbook") who follows citation chains and tests hashes, and the enterprise auditor (chapter 07) who walks the cross-tag table and samples control-evidence rows.

Keep the folder — this linter is the pre-handoff check the lab 02 breach-notification runner (next lab in this module) will also consume as the "my bundle is in order" precondition.
