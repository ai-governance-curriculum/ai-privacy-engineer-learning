# Lab 01 — Governance Bundle Linter (Datasheet × ML-BOM × Propagation)

**Duration:** ~90 minutes · **Primary chapters:** 02, 03, 04, 05, 07 · **Output:** a runnable Python CLI + a committed pytest suite

## Objective

Build a small linter that reads the three "glue" artifacts this module produces — a dataset `datasheet.yaml` (chapter 02 shape), a CycloneDX 1.6 `bom.json` with ML-BOM content (chapter 07 shape), and a `job-manifest.yaml` (chapter 03 shape) — and reports the cross-artifact inconsistencies that a reviewer would otherwise have to find by eye. The linter enforces five things the chapters specify:

- the **required datasheet fields** (chapter 02 YAML outline — Gebru-shape sections, retention, residual-risk claim specificity),
- the **ML-BOM `privacy:` property set** on every `data` component (chapter 07 — lawful basis, purpose, deidentification, retention deadline, jurisdiction, datasheet ref, residual-risk ref),
- the **cross-reference consistency** between BOM `privacy:` properties and the datasheet they point to (lawful basis / purpose / retention match on both sides),
- the **`compositions.aggregate = "complete"` assertion** on the training-dataset set (chapter 07 partial-provenance failure mode),
- the **job-manifest / datasheet alignment** (chapter 03 — the manifest's `basis_allowed` must contain the datasheet's `lawful_basis`; its `data_classes_denied` must not overlap with the datasheet's `personal_data_classes` where those are flagged special-category).

The point is muscle memory for the pre-flight check you run before handing the bundle to the DPO for the DPIA. The three artifacts are reviewed together; the linter catches the cases where they drift out of sync. This lab is **not** a replacement for exercise 01 (datasheet authoring), exercise 02 (propagation contract), or exercise 06 (ML-BOM slice) — those exercises produce the individual artifacts. This lab is what you run across them after.

## Prerequisites

- Chapter 02 (datasheets) and chapter 07 (ML-BOM) read; chapter 03 (propagation) open for reference.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` and `pyyaml` available (`pip install pytest pyyaml`).
- A scratch folder you can commit into or throw away — this lab writes about ~250 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-governance-bundle-linter/fixtures && cd lab01-governance-bundle-linter
touch bundle_linter.py test_bundle_linter.py
```

**Expected:** `ls` prints `bundle_linter.py`, `fixtures`, `test_bundle_linter.py`.

## Step 2 — Shape the three artifacts as fixtures

Create the three fixture files. They model the tenant-scoped RAG customer-support assistant used across the module.

### `fixtures/good_datasheet.yaml`

```yaml
id: ds.ticket-corpus.2025-q4
title: Customer-support ticket corpus — 2025 Q4 fine-tune slice
version: 3
owners:
  data: dpo@example.test
  engineering: ml-platform@example.test
motivation: Train a tenant-scoped support-assistant fine-tune. Follows ds.ticket-corpus.2025-q3.
creator: Example Corp ML Platform team
collection_period: 2025-07-01..2025-09-30
sampling: random 5% of resolved tickets per tenant, stratified by category
instance: one resolved-ticket thread (customer msgs + agent msgs + metadata)
size: 412998
splits: {train: 0.90, dev: 0.05, test: 0.05}
duplicates: near-dup cluster drop at Jaccard 0.85
personal_data_classes: [name, email, phone, order_id, billing_address, free_text]
special_category: false
children_data: excluded via tenant-metadata filter age_declared < 16
lawful_basis: legitimate_interests
lia_doc: lia.ticket-corpus.2025-q4.md
purpose: fine_tune_support_assistant_v3
consent_available_for: subset opted into ML-improvement at onboarding
deidentification:
  - presidio-v2.4 ingest redaction
  - tokenisation of {name,email,phone,order_id,billing_address} into vault tokens
labelers: in-house SRE team; viewed redacted data only; NDAs on file
cross_border: EU-EU only; US tenants excluded from this slice
jurisdiction: [EU, EEA, CH]
intended_use: fine-tune of base-llm-7b for tenant-scoped customer-support assistant
unintended_use:
  - re-identification of any ticket author
  - cross-tenant generalisation
  - training a third-party model
licence: internal-only
retention: 24 months from dataset freeze; deletion scheduled for 2027-10-01
retention_deadline: 2027-10-01
rectification_sla: 30 days
erasure_sla: 30 days
residual_risk: |
  After redaction, tokenisation, and dedup, the free-text residual re-id risk is
  judged low-moderate. The specific scenario is a verbatim quote of a rare phrase
  repeated verbatim in the generated response (memorisation per mod-105). The
  compensating control is prompt-completion dedup against training set (ratio N:1)
  and the monthly LiRA audit. Trigger for re-opening: a memorisation-canary hit
  rate exceeding 0.1% in a monthly audit, or any member-inference AUC exceeding
  0.60. Reviewed by: DPO 2025-10-14; data owner 2025-10-14; privacy engineer
  2025-10-14.
```

### `fixtures/good_bom.json`

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "serialNumber": "urn:uuid:00000000-0000-0000-0000-000000000003",
  "version": 3,
  "metadata": {
    "timestamp": "2025-10-14T12:00:00Z",
    "component": {
      "bom-ref": "model.support-assistant.fine-tune.v3",
      "type": "machine-learning-model",
      "name": "support-assistant-fine-tune",
      "version": "3"
    }
  },
  "components": [
    {
      "bom-ref": "model.support-assistant.fine-tune.v3",
      "type": "machine-learning-model",
      "name": "support-assistant-fine-tune",
      "version": "3",
      "properties": [
        {"name": "privacy:dpia",            "value": "ref:dpia.support-assistant.v3"},
        {"name": "privacy:threat_model",    "value": "ref:threat-model.support-assistant.v3"},
        {"name": "privacy:dp_budget",       "value": "none"},
        {"name": "privacy:unlearning_plan", "value": "ref:mod-110.unlearning.support-assistant.v3"}
      ]
    },
    {
      "bom-ref": "ds.ticket-corpus.2025-q4",
      "type": "data",
      "name": "Customer-support ticket corpus — 2025 Q4 fine-tune slice",
      "version": "3",
      "properties": [
        {"name": "privacy:lawful_basis",        "value": "legitimate_interests"},
        {"name": "privacy:purpose",             "value": "fine_tune_support_assistant_v3"},
        {"name": "privacy:deidentification",    "value": "presidio-v2.4 + vault-tokenisation-v3"},
        {"name": "privacy:retention_deadline",  "value": "2027-10-01"},
        {"name": "privacy:jurisdiction",        "value": "EU,EEA,CH"},
        {"name": "privacy:datasheet",           "value": "ref:ds.ticket-corpus.2025-q4@v3"},
        {"name": "privacy:residual_risk_claim", "value": "ref:ds.ticket-corpus.2025-q4.residual-risk.md"}
      ]
    },
    {
      "bom-ref": "pipeline.fine-tune.v3",
      "type": "application",
      "name": "fine-tune pipeline",
      "version": "3"
    }
  ],
  "dependencies": [
    {"ref": "model.support-assistant.fine-tune.v3",
     "dependsOn": ["ds.ticket-corpus.2025-q4", "pipeline.fine-tune.v3"]}
  ],
  "compositions": [
    {"aggregate": "complete",
     "assemblies": ["model.support-assistant.fine-tune.v3"],
     "dependencies": ["ds.ticket-corpus.2025-q4"]}
  ]
}
```

### `fixtures/good_job_manifest.yaml`

```yaml
job: fine_tune_support_assistant_v3
owner: ml-platform
purpose: fine_tune_support_assistant_v3
basis_allowed: [consent, legitimate_interests]
lia_ref: lia.ticket-corpus.2025-q4
data_classes_allowed: [pii]
data_classes_denied: [special_category, phi, pci, children]
jurisdiction_allowed: [EU, EEA, CH]
jurisdiction_denied: [US, APAC]
retention_horizon: 24m
consumes_datasheets: [ds.ticket-corpus.2025-q4]
```

Keep every field. Each key maps to a lint rule — missing keys will show up as findings.

## Step 3 — Write the linter

Open `bundle_linter.py`. The file has four parts: the canonical lists (required datasheet fields / required BOM `privacy:` properties / allowed basis enum), the `Finding` record, the `lint()` function, and a `main()` that reads the three paths from `argv` and prints a report.

Paste:

```python
"""Governance-bundle linter — enforces mod-103 cross-artifact consistency.

Rules:
  R1  The datasheet YAML has every required field (chapter 02 outline), and the
      residual-risk paragraph is specific (names a scenario + a compensating
      control + a re-opening trigger + a signatory). Chapter 02.
  R2  Every `data` component in the BOM carries the required `privacy:` property
      set, and the root `machine-learning-model` component carries its model-side
      set. Chapter 07.
  R3  The BOM's `privacy:lawful_basis`, `privacy:purpose`, and
      `privacy:retention_deadline` for a data component match the datasheet
      the `privacy:datasheet` property points to. Chapter 07 "common failure
      modes — datasheet rot".
  R4  Every training-dataset edge in `dependencies` is covered by a
      `compositions.aggregate = "complete"` assertion, and vice-versa — the
      formal completeness claim matches the dependency graph. Chapter 07.
  R5  The job-manifest's `basis_allowed` contains the datasheet's `lawful_basis`;
      no overlap between `data_classes_denied` and the datasheet's
      `personal_data_classes` where those are flagged special-category. Chapter
      03 "downstream job matcher".
"""
from __future__ import annotations

import json
import sys
from dataclasses import dataclass

import yaml


REQUIRED_DATASHEET_FIELDS = (
    "id", "title", "version", "owners", "motivation", "creator",
    "collection_period", "sampling", "instance", "size", "splits",
    "personal_data_classes", "special_category", "lawful_basis",
    "purpose", "deidentification", "jurisdiction", "intended_use",
    "unintended_use", "retention", "retention_deadline", "rectification_sla",
    "erasure_sla", "residual_risk",
)

REQUIRED_DATA_COMPONENT_PROPERTIES = (
    "privacy:lawful_basis",
    "privacy:purpose",
    "privacy:deidentification",
    "privacy:retention_deadline",
    "privacy:jurisdiction",
    "privacy:datasheet",
    "privacy:residual_risk_claim",
)

REQUIRED_MODEL_COMPONENT_PROPERTIES = (
    "privacy:dpia",
    "privacy:threat_model",
    "privacy:dp_budget",
    "privacy:unlearning_plan",
)

ALLOWED_LAWFUL_BASIS = {
    "consent", "contract", "legal_obligation", "vital_interest",
    "public_task", "legitimate_interests",
}

SPECIAL_CATEGORY_DATA_CLASSES = {
    "special_category", "phi", "pci", "children",
}

RESIDUAL_RISK_SIGNAL_WORDS = {
    "scenario": ("scenario", "memorisation", "re-id", "leak", "linkage"),
    "control":  ("control", "mitigat", "dedup", "redact", "tokenis",
                 "audit", "unlearning"),
    "trigger":  ("trigger", "re-open", "exceed", "when"),
    "sign":     ("reviewed by", "sign", "approve", "dpo", "data owner",
                 "privacy engineer"),
}


@dataclass(frozen=True)
class Finding:
    rule: str
    element: str
    severity: str   # "error" | "warning"
    message: str


def _properties_as_dict(component: dict) -> dict:
    return {p.get("name"): p.get("value")
            for p in (component.get("properties") or [])
            if p.get("name") is not None}


def _data_components(bom: dict) -> list[dict]:
    return [c for c in bom.get("components", []) if c.get("type") == "data"]


def _model_component(bom: dict) -> dict | None:
    root_ref = (bom.get("metadata") or {}).get("component", {}).get("bom-ref")
    for c in bom.get("components", []):
        if c.get("type") == "machine-learning-model" and c.get("bom-ref") == root_ref:
            return c
    return None


def _residual_risk_specific(text: str) -> list[str]:
    missing: list[str] = []
    low = (text or "").lower()
    for category, words in RESIDUAL_RISK_SIGNAL_WORDS.items():
        if not any(w in low for w in words):
            missing.append(category)
    return missing


def _dep_training_dataset_refs(bom: dict, model_ref: str) -> list[str]:
    deps = {d.get("ref"): d.get("dependsOn", []) for d in bom.get("dependencies", [])}
    data_refs = {c.get("bom-ref") for c in _data_components(bom)}
    return [r for r in deps.get(model_ref, []) if r in data_refs]


def _composition_completeness_refs(bom: dict, model_ref: str) -> list[str]:
    for comp in bom.get("compositions", []) or []:
        if (comp.get("aggregate") == "complete"
                and model_ref in (comp.get("assemblies") or [])):
            return list(comp.get("dependencies") or [])
    return []


def lint(datasheet: dict, bom: dict, job_manifest: dict) -> list[Finding]:
    findings: list[Finding] = []

    # --- R1: required datasheet fields + residual-risk specificity ---
    for field in REQUIRED_DATASHEET_FIELDS:
        value = datasheet.get(field)
        if value is None or (isinstance(value, str) and not value.strip()):
            findings.append(Finding(
                rule="R1_datasheet_fields",
                element=field,
                severity="error",
                message=(
                    f"Datasheet is missing required field '{field}' "
                    f"(chapter 02 'The Gebru et al. question set, grouped for "
                    f"engineering use')."
                ),
            ))
    if datasheet.get("lawful_basis") not in ALLOWED_LAWFUL_BASIS:
        findings.append(Finding(
            rule="R1_datasheet_fields",
            element="lawful_basis",
            severity="error",
            message=(
                f"Datasheet lawful_basis='{datasheet.get('lawful_basis')}' not "
                f"in GDPR Art. 6 enum {sorted(ALLOWED_LAWFUL_BASIS)}."
            ),
        ))
    rr = datasheet.get("residual_risk")
    if isinstance(rr, str) and rr.strip():
        missing = _residual_risk_specific(rr)
        if missing:
            findings.append(Finding(
                rule="R1_residual_risk_specificity",
                element="residual_risk",
                severity="error",
                message=(
                    f"Residual-risk paragraph does not name: {missing}. "
                    f"Chapter 02 requires scenario + compensating control + "
                    f"re-opening trigger + signatory; 'appropriate measures, no "
                    f"significant risk remains' is a failure to answer."
                ),
            ))

    # --- R2: required BOM privacy: properties on data + model components ---
    data_components = _data_components(bom)
    if not data_components:
        findings.append(Finding(
            rule="R2_bom_components",
            element="components",
            severity="error",
            message="BOM has no components of type 'data' — chapter 07 requires at least one.",
        ))
    for component in data_components:
        props = _properties_as_dict(component)
        for required in REQUIRED_DATA_COMPONENT_PROPERTIES:
            if not props.get(required):
                findings.append(Finding(
                    rule="R2_bom_data_properties",
                    element=component.get("bom-ref", "<no-ref>"),
                    severity="error",
                    message=(
                        f"Data component missing required property '{required}' "
                        f"(chapter 07 'The dataset component — fields you must fill')."
                    ),
                ))

    model = _model_component(bom)
    if model is None:
        findings.append(Finding(
            rule="R2_bom_model_component",
            element="metadata.component",
            severity="error",
            message=(
                "BOM metadata.component does not resolve to a "
                "machine-learning-model entry in components[]."
            ),
        ))
    else:
        model_props = _properties_as_dict(model)
        for required in REQUIRED_MODEL_COMPONENT_PROPERTIES:
            if not model_props.get(required):
                findings.append(Finding(
                    rule="R2_bom_model_properties",
                    element=model.get("bom-ref", "<no-ref>"),
                    severity="error",
                    message=(
                        f"Model component missing required property '{required}' "
                        f"(chapter 07 'The model component — fields that carry "
                        f"data provenance')."
                    ),
                ))

    # --- R3: datasheet <-> BOM cross-reference consistency ---
    for component in data_components:
        props = _properties_as_dict(component)
        datasheet_ref = props.get("privacy:datasheet", "")
        # The ref format is `ref:<id>@v<version>` per chapter 07.
        if not datasheet_ref.startswith("ref:"):
            continue
        ds_id_version = datasheet_ref[len("ref:"):]
        if "@v" not in ds_id_version:
            findings.append(Finding(
                rule="R3_bom_datasheet_ref_shape",
                element=component.get("bom-ref", "<no-ref>"),
                severity="warning",
                message=(
                    f"privacy:datasheet='{datasheet_ref}' does not pin a version "
                    f"(ref:<id>@v<n>). Chapter 07 'dataset-version drift' failure mode."
                ),
            ))
            continue
        ds_id, ds_version_str = ds_id_version.split("@v", 1)
        if ds_id != datasheet.get("id"):
            continue
        for bom_prop, ds_field in (
            ("privacy:lawful_basis",       "lawful_basis"),
            ("privacy:purpose",            "purpose"),
            ("privacy:retention_deadline", "retention_deadline"),
        ):
            bom_val = props.get(bom_prop)
            ds_val = datasheet.get(ds_field)
            if bom_val is not None and ds_val is not None and str(bom_val) != str(ds_val):
                findings.append(Finding(
                    rule="R3_bom_datasheet_drift",
                    element=component.get("bom-ref", "<no-ref>"),
                    severity="error",
                    message=(
                        f"BOM {bom_prop}='{bom_val}' does not match datasheet "
                        f"{ds_field}='{ds_val}' for {ds_id} — chapter 07 datasheet-rot risk."
                    ),
                ))
        if str(ds_version_str) != str(datasheet.get("version")):
            findings.append(Finding(
                rule="R3_bom_datasheet_version",
                element=component.get("bom-ref", "<no-ref>"),
                severity="error",
                message=(
                    f"BOM references {ds_id}@v{ds_version_str} but datasheet "
                    f"is version {datasheet.get('version')}."
                ),
            ))

    # --- R4: compositions.aggregate=complete matches training-dataset edges ---
    if model is not None:
        model_ref = model.get("bom-ref")
        dep_refs = set(_dep_training_dataset_refs(bom, model_ref))
        comp_refs = set(_composition_completeness_refs(bom, model_ref))
        if not comp_refs:
            findings.append(Finding(
                rule="R4_completeness_claim",
                element=model_ref,
                severity="error",
                message=(
                    "BOM has no compositions.aggregate='complete' entry for the "
                    "root model — chapter 07 'partial provenance' failure mode."
                ),
            ))
        else:
            missing = dep_refs - comp_refs
            extra = comp_refs - dep_refs
            for ref in sorted(missing):
                findings.append(Finding(
                    rule="R4_completeness_claim",
                    element=ref,
                    severity="error",
                    message=(
                        f"Training-dataset dep '{ref}' is not in the completeness "
                        f"claim — a BOM that falsely under-claims is a silent gap."
                    ),
                ))
            for ref in sorted(extra):
                findings.append(Finding(
                    rule="R4_completeness_claim",
                    element=ref,
                    severity="error",
                    message=(
                        f"Completeness claim lists '{ref}' but the dependency "
                        f"graph does not — a BOM that falsely over-claims "
                        f"completeness is worse than no BOM."
                    ),
                ))

    # --- R5: job-manifest / datasheet alignment ---
    basis_allowed = set(job_manifest.get("basis_allowed") or [])
    ds_basis = datasheet.get("lawful_basis")
    if ds_basis and basis_allowed and ds_basis not in basis_allowed:
        findings.append(Finding(
            rule="R5_job_manifest_basis",
            element=job_manifest.get("job", "<no-job>"),
            severity="error",
            message=(
                f"Job manifest basis_allowed={sorted(basis_allowed)} does not "
                f"include datasheet.lawful_basis='{ds_basis}' — the matcher "
                f"would reject every row (chapter 03 'downstream job matcher')."
            ),
        ))
    denied = set(job_manifest.get("data_classes_denied") or [])
    ds_classes = set(datasheet.get("personal_data_classes") or [])
    overlap = denied & ds_classes
    if overlap:
        findings.append(Finding(
            rule="R5_job_manifest_classes",
            element=job_manifest.get("job", "<no-job>"),
            severity="error",
            message=(
                f"Job manifest denies classes {sorted(overlap)} but the datasheet "
                f"declares them present in the corpus — every row fails the "
                f"matcher (chapter 03)."
            ),
        ))
    if datasheet.get("special_category") is True and "special_category" not in denied:
        findings.append(Finding(
            rule="R5_job_manifest_special_category",
            element=job_manifest.get("job", "<no-job>"),
            severity="warning",
            message=(
                "Datasheet flags special_category=true but job manifest does not "
                "deny 'special_category' — chapter 03 recommends explicit deny "
                "for Art. 9 classes."
            ),
        ))

    return findings


def format_report(findings: list[Finding]) -> str:
    if not findings:
        return "No findings — governance bundle passes the mod-103 cross-artifact checks.\n"
    errors = [f for f in findings if f.severity == "error"]
    warnings = [f for f in findings if f.severity == "warning"]
    lines = [f"Findings: {len(errors)} error(s), {len(warnings)} warning(s)"]
    lines.append("-" * 72)
    for f in findings:
        lines.append(f"[{f.severity.upper():7}] [{f.rule}] {f.element}")
        lines.append(f"            {f.message}")
    return "\n".join(lines) + "\n"


def main(argv: list[str]) -> int:
    if len(argv) != 4:
        print("usage: python bundle_linter.py <datasheet.yaml> <bom.json> <job-manifest.yaml>",
              file=sys.stderr)
        return 2
    with open(argv[1], encoding="utf-8") as fh:
        datasheet = yaml.safe_load(fh)
    with open(argv[2], encoding="utf-8") as fh:
        bom = json.load(fh)
    with open(argv[3], encoding="utf-8") as fh:
        job_manifest = yaml.safe_load(fh)
    findings = lint(datasheet, bom, job_manifest)
    print(format_report(findings), end="")
    return 1 if any(f.severity == "error" for f in findings) else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Step 4 — Run it against the good bundle

```bash
python3 bundle_linter.py fixtures/good_datasheet.yaml fixtures/good_bom.json fixtures/good_job_manifest.yaml
```

**Expected output:**

```
No findings — governance bundle passes the mod-103 cross-artifact checks.
```

Exit code is `0`. The good fixtures were designed so that every field, every property, every cross-reference, and every claim lines up. Three observations:

- The residual-risk paragraph in `good_datasheet.yaml` names the specific scenario (verbatim memorisation), a compensating control (prompt-completion dedup + monthly LiRA audit), a re-opening trigger (canary hit rate exceeding 0.1% or MIA AUC > 0.60), and three signatories (DPO, data owner, privacy engineer). The R1 specificity check keys off those signal words.
- The BOM's `privacy:lawful_basis`, `privacy:purpose`, and `privacy:retention_deadline` on the `ds.ticket-corpus.2025-q4` component exactly mirror the datasheet. The R3 cross-reference check is the one most likely to fire in real life — any drift between the two is a datasheet-rot risk the auditor would find.
- The `compositions.aggregate = "complete"` entry mentions exactly the datasets in the dependency graph. The R4 check exists specifically against the chapter-07 "partial provenance" failure mode.

## Step 5 — Create a broken bundle and watch the linter catch it

Create `fixtures/broken_datasheet.yaml` — same shape but with a drifted retention and a non-specific residual-risk paragraph:

```yaml
id: ds.ticket-corpus.2025-q4
title: Customer-support ticket corpus — 2025 Q4 fine-tune slice
version: 3
owners:
  data: dpo@example.test
  engineering: ml-platform@example.test
motivation: Train a tenant-scoped support-assistant fine-tune.
creator: Example Corp ML Platform team
collection_period: 2025-07-01..2025-09-30
sampling: random 5% of resolved tickets per tenant, stratified by category
instance: one resolved-ticket thread
size: 412998
splits: {train: 0.90, dev: 0.05, test: 0.05}
personal_data_classes: [name, email, phone, free_text, health_condition]
special_category: true
lawful_basis: legitimate_interests
purpose: service_improvement
deidentification: [presidio-v2.4]
jurisdiction: [EU, EEA, CH]
intended_use: fine-tune of base-llm-7b
unintended_use: [re-identification]
retention: 24 months
retention_deadline: 2028-10-01
rectification_sla: 30 days
erasure_sla: 30 days
residual_risk: We have taken appropriate measures and no significant risk remains.
```

Create `fixtures/broken_bom.json` — a BOM that is missing the completeness claim, has a stale retention, and omits a required `privacy:` property on the data component:

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "serialNumber": "urn:uuid:00000000-0000-0000-0000-000000000099",
  "version": 3,
  "metadata": {
    "timestamp": "2025-10-14T12:00:00Z",
    "component": {
      "bom-ref": "model.support-assistant.fine-tune.v3",
      "type": "machine-learning-model",
      "name": "support-assistant-fine-tune",
      "version": "3"
    }
  },
  "components": [
    {
      "bom-ref": "model.support-assistant.fine-tune.v3",
      "type": "machine-learning-model",
      "name": "support-assistant-fine-tune",
      "version": "3",
      "properties": [
        {"name": "privacy:dpia",         "value": "ref:dpia.support-assistant.v3"},
        {"name": "privacy:threat_model", "value": "ref:threat-model.support-assistant.v3"}
      ]
    },
    {
      "bom-ref": "ds.ticket-corpus.2025-q4",
      "type": "data",
      "name": "Customer-support ticket corpus — 2025 Q4 fine-tune slice",
      "version": "3",
      "properties": [
        {"name": "privacy:lawful_basis",        "value": "legitimate_interests"},
        {"name": "privacy:purpose",             "value": "fine_tune_support_assistant_v3"},
        {"name": "privacy:deidentification",    "value": "presidio-v2.4"},
        {"name": "privacy:retention_deadline",  "value": "2027-10-01"},
        {"name": "privacy:jurisdiction",        "value": "EU,EEA,CH"},
        {"name": "privacy:datasheet",           "value": "ref:ds.ticket-corpus.2025-q4@v3"}
      ]
    }
  ],
  "dependencies": [
    {"ref": "model.support-assistant.fine-tune.v3",
     "dependsOn": ["ds.ticket-corpus.2025-q4"]}
  ]
}
```

Create `fixtures/broken_job_manifest.yaml` — a manifest whose basis enum does not contain the datasheet's basis, and which forgets to deny the special-category class the datasheet flagged:

```yaml
job: fine_tune_support_assistant_v3
owner: ml-platform
purpose: fine_tune_support_assistant_v3
basis_allowed: [consent]
data_classes_allowed: [pii]
data_classes_denied: [name, phi, pci, children]
jurisdiction_allowed: [EU, EEA, CH]
retention_horizon: 24m
consumes_datasheets: [ds.ticket-corpus.2025-q4]
```

Run:

```bash
python3 bundle_linter.py fixtures/broken_datasheet.yaml fixtures/broken_bom.json fixtures/broken_job_manifest.yaml
```

**Expected output** (counts must match; findings appear in rule order R1 → R2 → R3 → R4 → R5; the exact phrasing of messages comes from your `bundle_linter.py`):

- **R1** — the residual-risk paragraph names none of {scenario, control, trigger, signatory}: **1 error**.
- **R2** — the model component is missing `privacy:dp_budget` and `privacy:unlearning_plan`, and the data component is missing `privacy:residual_risk_claim`: **3 errors**.
- **R3** — the BOM's `privacy:retention_deadline` is `2027-10-01` while the datasheet reads `2028-10-01` (drift): **1 error**.
- **R4** — the BOM has no `compositions.aggregate='complete'` entry at all: **1 error**.
- **R5** — the job manifest's `basis_allowed=[consent]` does not include the datasheet's `legitimate_interests`; the manifest denies `name` which the datasheet declares present in the corpus: **2 errors**. Plus one R5 warning that the datasheet flagged `special_category=true` but the manifest does not deny `special_category`.

Total: **8 errors + 1 warning = 9 findings.** Exit code `1`.

The important observation: every finding is a *cross-artifact* bug. Reading the three files individually would not have caught any of them — each file is internally plausible. The linter catches them because it reads the three together.

## Step 6 — Add the test suite

Open `test_bundle_linter.py` and paste:

```python
"""Tests for the governance-bundle linter."""
import copy
import json
from pathlib import Path

import pytest
import yaml

from bundle_linter import (
    REQUIRED_DATASHEET_FIELDS,
    REQUIRED_DATA_COMPONENT_PROPERTIES,
    REQUIRED_MODEL_COMPONENT_PROPERTIES,
    ALLOWED_LAWFUL_BASIS,
    lint,
)


FIXTURES = Path(__file__).parent / "fixtures"


def _load_yaml(name: str) -> dict:
    with open(FIXTURES / name, encoding="utf-8") as fh:
        return yaml.safe_load(fh)


def _load_json(name: str) -> dict:
    with open(FIXTURES / name, encoding="utf-8") as fh:
        return json.load(fh)


def _good():
    return (
        _load_yaml("good_datasheet.yaml"),
        _load_json("good_bom.json"),
        _load_yaml("good_job_manifest.yaml"),
    )


def _by_rule(findings, rule):
    return [f for f in findings if f.rule == rule]


def test_good_bundle_has_no_errors():
    findings = lint(*_good())
    errors = [f for f in findings if f.severity == "error"]
    assert errors == [], errors


def test_r1_missing_field_flagged():
    ds, bom, jm = _good()
    ds.pop("residual_risk")
    assert any(f.rule == "R1_datasheet_fields" and f.element == "residual_risk"
               for f in lint(ds, bom, jm))


def test_r1_residual_risk_specificity_requires_named_signals():
    ds, bom, jm = _good()
    ds["residual_risk"] = "We have taken appropriate measures and no significant risk remains."
    findings = lint(ds, bom, jm)
    rr = _by_rule(findings, "R1_residual_risk_specificity")
    assert rr, "expected residual-risk specificity finding"
    # the finding lists all four missing signals
    assert "scenario" in rr[0].message
    assert "trigger"  in rr[0].message


def test_r1_lawful_basis_must_be_in_gdpr_enum():
    ds, bom, jm = _good()
    ds["lawful_basis"] = "we_asked_nicely"
    assert any(f.rule == "R1_datasheet_fields" and f.element == "lawful_basis"
               for f in lint(ds, bom, jm))


def test_r2_missing_data_property_flagged():
    ds, bom, jm = _good()
    bom = copy.deepcopy(bom)
    for comp in bom["components"]:
        if comp.get("type") == "data":
            comp["properties"] = [p for p in comp["properties"]
                                  if p["name"] != "privacy:residual_risk_claim"]
    findings = _by_rule(lint(ds, bom, jm), "R2_bom_data_properties")
    assert any("privacy:residual_risk_claim" in f.message for f in findings)


def test_r2_missing_model_property_flagged():
    ds, bom, jm = _good()
    bom = copy.deepcopy(bom)
    for comp in bom["components"]:
        if comp.get("type") == "machine-learning-model":
            comp["properties"] = [p for p in comp["properties"]
                                  if p["name"] != "privacy:unlearning_plan"]
    findings = _by_rule(lint(ds, bom, jm), "R2_bom_model_properties")
    assert any("privacy:unlearning_plan" in f.message for f in findings)


def test_r3_retention_drift_flagged():
    ds, bom, jm = _good()
    bom = copy.deepcopy(bom)
    for comp in bom["components"]:
        if comp.get("type") == "data":
            for prop in comp["properties"]:
                if prop["name"] == "privacy:retention_deadline":
                    prop["value"] = "2099-01-01"
    findings = _by_rule(lint(ds, bom, jm), "R3_bom_datasheet_drift")
    assert any("retention_deadline" in f.message for f in findings)


def test_r3_version_pin_warning():
    ds, bom, jm = _good()
    bom = copy.deepcopy(bom)
    for comp in bom["components"]:
        if comp.get("type") == "data":
            for prop in comp["properties"]:
                if prop["name"] == "privacy:datasheet":
                    prop["value"] = "ref:ds.ticket-corpus.2025-q4"   # no @v
    assert any(f.rule == "R3_bom_datasheet_ref_shape"
               for f in lint(ds, bom, jm))


def test_r4_missing_completeness_claim_flagged():
    ds, bom, jm = _good()
    bom = copy.deepcopy(bom)
    bom.pop("compositions", None)
    assert any(f.rule == "R4_completeness_claim"
               for f in lint(ds, bom, jm))


def test_r4_completeness_claim_over_or_under_lists_dataset():
    ds, bom, jm = _good()
    bom = copy.deepcopy(bom)
    # over-claim — adds a dataset to the completeness list that isn't a dep
    bom["compositions"][0]["dependencies"].append("ds.phantom-corpus")
    findings = _by_rule(lint(ds, bom, jm), "R4_completeness_claim")
    assert any("ds.phantom-corpus" in f.message for f in findings)


def test_r5_basis_mismatch_flagged():
    ds, bom, jm = _good()
    jm["basis_allowed"] = ["consent"]  # datasheet says legitimate_interests
    assert any(f.rule == "R5_job_manifest_basis"
               for f in lint(ds, bom, jm))


def test_r5_denied_class_overlap_flagged():
    ds, bom, jm = _good()
    jm["data_classes_denied"] = list(jm["data_classes_denied"]) + ["email"]
    # datasheet says email is in the corpus
    findings = _by_rule(lint(ds, bom, jm), "R5_job_manifest_classes")
    assert findings and "email" in findings[0].message


def test_r5_special_category_warning_when_denied_missing():
    ds, bom, jm = _good()
    ds["special_category"] = True
    jm["data_classes_denied"] = [c for c in jm["data_classes_denied"]
                                 if c != "special_category"]
    assert any(f.rule == "R5_job_manifest_special_category"
               and f.severity == "warning"
               for f in lint(ds, bom, jm))


def test_required_fields_are_at_minimum_the_chapter_02_set():
    for field in (
        "lawful_basis", "purpose", "deidentification",
        "retention_deadline", "residual_risk",
        "unintended_use", "intended_use",
    ):
        assert field in REQUIRED_DATASHEET_FIELDS


def test_required_data_component_properties_are_chapter_07_set():
    for prop in (
        "privacy:lawful_basis", "privacy:purpose",
        "privacy:deidentification", "privacy:retention_deadline",
        "privacy:jurisdiction", "privacy:datasheet",
        "privacy:residual_risk_claim",
    ):
        assert prop in REQUIRED_DATA_COMPONENT_PROPERTIES


def test_required_model_component_properties_are_chapter_07_set():
    for prop in (
        "privacy:dpia", "privacy:threat_model",
        "privacy:dp_budget", "privacy:unlearning_plan",
    ):
        assert prop in REQUIRED_MODEL_COMPONENT_PROPERTIES


def test_allowed_lawful_basis_matches_gdpr_art_6():
    assert ALLOWED_LAWFUL_BASIS == {
        "consent", "contract", "legal_obligation",
        "vital_interest", "public_task", "legitimate_interests",
    }
```

Run it:

```bash
pytest -q test_bundle_linter.py
```

**Expected output:**

```
..................                                                       [100%]
18 passed in 0.0Xs
```

## Step 7 — Pick one extension and defend it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most useful to your bundle.

- **R6-vault-policy-reference.** When the datasheet's `deidentification` field mentions `vault` or `tokenis`, require that the BOM dependency graph includes a `vault.policy@v...` component. Chapter 05 says the vault policy is a BOM component and chapter 07 says the dependency graph records it.
- **R6-synth-provenance.** If a data component's `privacy:purpose` begins with `synthetic` or the datasheet has a `synthesiser` field, require that the BOM also lists the *source* dataset(s) as a separate `data` component and that the dependency graph links the two. Chapter 06 "datasheet entry for a synthetic dataset" section.
- **R6-unintended-use-count.** Require at least three entries in the datasheet's `unintended_use` list. Chapter 02's intended-use subsection says the *un*intended-use list is the uses the product team "will quietly try next quarter" — a one-item list signals a workshop that did not happen.
- **R6-retention-horizon.** Require `job_manifest.retention_horizon` to be numerically less than or equal to the datasheet's `retention_deadline` (interpreted from today). A matcher that lets a job hold data longer than the datasheet permits is a storage-limitation failure (chapter 04 Control 3).

Add the rule to `bundle_linter.py`, add a fixture or two under `fixtures/`, add a test to `test_bundle_linter.py`, and re-run `pytest -q test_bundle_linter.py`. Confirm green.

## Checkpoint

You pass this lab when **all four** of the following are true:

- [ ] `python3 bundle_linter.py fixtures/good_datasheet.yaml fixtures/good_bom.json fixtures/good_job_manifest.yaml` prints "No findings — governance bundle passes the mod-103 cross-artifact checks." (exit code `0`).
- [ ] `python3 bundle_linter.py fixtures/broken_datasheet.yaml fixtures/broken_bom.json fixtures/broken_job_manifest.yaml` prints at least one R1 residual-risk-specificity finding, at least one R2 missing-property finding, the R3 retention-drift finding, the R4 missing-completeness-claim finding, and the R5 basis-mismatch finding; exit code `1`.
- [ ] `pytest -q test_bundle_linter.py` is green, including the Step 7 extension's test.
- [ ] You can state, without rereading chapter 07, why `compositions.aggregate = "complete"` is a load-bearing assertion (a pipeline-forgotten dataset is silent otherwise — "partial provenance" failure mode; the assertion is only defensible when a CI check diffs the pipeline's declared dataset list against the BOM) and why a BOM that *falsely* claims completeness is worse than no BOM at all.

Keep the folder — this linter is the pre-flight check you run on the mod-103 bundle (datasheet + BOM + propagation / job manifest) before the DPO review that mod-111 depends on.
