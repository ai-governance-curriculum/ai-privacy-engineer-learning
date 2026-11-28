# Lab 01 — Jurisdiction-Trigger CLI for AI Use Cases

**Duration:** ~90 minutes · **Primary chapters:** 01, 02, 04, 05, 06 · **Output:** a runnable Python CLI + a committed test suite

## Objective

Build a small command-line tool that reads a one-screen JSON description of an AI use case (residency, data classes, sectoral context, decision shape) and prints the **union of privacy regimes that apply** with a terse reason per regime. The point is to feel the chapter-01 "trigger the law before you argue about it" mental model in code — you add a new state law or sector trigger in minutes, not in a textbook rewrite.

This lab is **not** a replacement for `exercise-03`'s sector-trigger decision diagram. The diagram is the artifact you show product teams; the CLI is the muscle-memory you build for yourself.

## Prerequisites

- Chapters 02 (GDPR), 04 (CCPA / CPRA / state matrix), 05 (HIPAA / FERPA / COPPA / GLBA), and 06 (PIPL / PIPEDA / LGPD) read.
- Python 3.10+ on your machine (`python3 --version` returns `3.10` or later).
- `pytest` available (`pip install pytest`).
- A scratch folder you can commit into or throw away — this lab writes about ~150 lines total.

## Step 1 — Lay out the project

Create a scratch directory and the three empty files you'll populate:

```bash
mkdir -p lab01-jurisdiction-trigger && cd lab01-jurisdiction-trigger
touch triggers.py usecase.json test_triggers.py
```

**Expected:** `ls` prints the three files, all zero bytes.

## Step 2 — Model the use case as JSON

A use case needs only the facts a trigger rule reads. Open `usecase.json` and paste:

```json
{
  "data_subject_regions": ["EU", "US-CA", "US-VA", "BR", "CN"],
  "data_classes": ["account_profile", "order_history", "health_notes"],
  "sectors": ["health_provider"],
  "has_customer_relationship_in_scope_financial_institution": false,
  "service_directed_to_under_13": false,
  "actual_knowledge_users_under_13": false,
  "processes_education_records_of_covered_institution": false,
  "decision_shape": {
    "solely_automated": true,
    "legal_or_similar_significant_effect": true
  }
}
```

Keep every field. Each key maps to a trigger the CLI reads — missing keys will fail loudly.

## Step 3 — Implement the trigger rules

Open `triggers.py`. The file has three parts: a `Trigger` record, the rule set, and a `main()` that reads `argv[1]` as a path and prints a report.

Paste:

```python
"""Jurisdiction-trigger CLI — maps a use-case JSON to the union of
privacy regimes that apply, with a one-line reason per regime.

Chapter references (mod-101):
  - GDPR scope: ch. 02 "The eight-article checklist" + ch. 01 reading pass
  - CCPA / CPRA + state matrix: ch. 04 "Who is covered"
  - HIPAA / FERPA / COPPA / GLBA: ch. 05 "The trigger map"
  - PIPL / PIPEDA / LGPD: ch. 06
"""
from __future__ import annotations

import json
import sys
from dataclasses import dataclass


@dataclass(frozen=True)
class Trigger:
    regime: str
    reason: str
    chapter: str


def evaluate(uc: dict) -> list[Trigger]:
    """Return every regime that fires for the given use case."""
    hits: list[Trigger] = []
    regions = set(uc["data_subject_regions"])
    classes = set(uc["data_classes"])
    sectors = set(uc["sectors"])
    decision = uc["decision_shape"]

    # --- GDPR (ch. 02) ---
    if "EU" in regions:
        hits.append(Trigger(
            "GDPR",
            "EU data subjects in scope — Art. 5/6/9/17/22/25/32/35 checklist runs",
            "ch. 02",
        ))
        if decision["solely_automated"] and decision["legal_or_similar_significant_effect"]:
            hits.append(Trigger(
                "GDPR Art. 22",
                "Solely automated decision with legal / similar-significant effect — "
                "human-intervention + contestation + meaningful-information surface",
                "ch. 02",
            ))

    # --- CCPA / CPRA + ADMT (ch. 04) ---
    if "US-CA" in regions:
        hits.append(Trigger(
            "CCPA / CPRA",
            "California-resident personal information — rights set, GPC, sensitive-data limit-use",
            "ch. 04",
        ))
        if decision["solely_automated"] and decision["legal_or_similar_significant_effect"]:
            hits.append(Trigger(
                "CPPA ADMT",
                "Significant decision via automated decisionmaking — pre-use notice, "
                "opt-out, access-to-ADMT-information, risk assessment",
                "ch. 04",
            ))

    # --- US state matrix (ch. 04 diff-against-CCPA pattern) ---
    for state_code in regions & {
        "US-VA", "US-CO", "US-CT", "US-UT", "US-OR", "US-TX", "US-TN",
        "US-NJ", "US-FL", "US-NH", "US-MD", "US-MN", "US-DE", "US-RI", "US-IN",
    }:
        hits.append(Trigger(
            f"State comprehensive privacy — {state_code}",
            "State-resident coverage above threshold — diff against CCPA baseline, "
            "most states require opt-in to sensitive data (shape delta vs. CCPA)",
            "ch. 04",
        ))

    # --- HIPAA (ch. 05) ---
    if "health_provider" in sectors and "health_notes" in classes:
        hits.append(Trigger(
            "HIPAA",
            "PHI processed on behalf of a covered entity — BAA, minimum necessary, "
            "access + audit, de-identification path, breach-notification clock",
            "ch. 05",
        ))

    # --- FERPA (ch. 05) ---
    if uc["processes_education_records_of_covered_institution"]:
        hits.append(Trigger(
            "FERPA",
            "Education records of a covered institution — written-agreement / "
            "school-official exception, student access, no-redisclosure",
            "ch. 05",
        ))

    # --- COPPA (ch. 05) ---
    if uc["service_directed_to_under_13"] or uc["actual_knowledge_users_under_13"]:
        hits.append(Trigger(
            "COPPA",
            "Children under 13 in scope — VPC, notice, minimisation, retention, "
            "no targeted advertising without VPC",
            "ch. 05",
        ))

    # --- GLBA Safeguards (ch. 05) ---
    if uc["has_customer_relationship_in_scope_financial_institution"]:
        hits.append(Trigger(
            "GLBA Safeguards Rule",
            "Customer non-public personal info at a financial institution — "
            "written info-security program, MFA, encryption, pen-test, IR, "
            "service-provider oversight, board reporting",
            "ch. 05",
        ))

    # --- PIPL / PIPEDA / LGPD (ch. 06) ---
    if "CN" in regions:
        hits.append(Trigger(
            "PIPL",
            "PRC data subjects — consent primary (no legitimate interests), "
            "cross-border mechanism required, Art. 24 ADM refusal surface",
            "ch. 06",
        ))
    if "CA-CA" in regions or "CA-QC" in regions or "CA" in regions:
        hits.append(Trigger(
            "PIPEDA (+ Quebec Law 25 where applicable)",
            "Canadian subjects — GDPR-adjacent, OPC breach notification on "
            "real-risk-of-significant-harm; Quebec adds profiling / ADM consent",
            "ch. 06",
        ))
    if "BR" in regions:
        hits.append(Trigger(
            "LGPD",
            "Brazilian subjects — ANPD enforcement, Art. 20 human-review of "
            "solely-automated decisions, RIPD where high risk",
            "ch. 06",
        ))

    return hits


def main(argv: list[str]) -> int:
    if len(argv) != 2:
        print("usage: python triggers.py <usecase.json>", file=sys.stderr)
        return 2
    with open(argv[1], encoding="utf-8") as fh:
        uc = json.load(fh)

    hits = evaluate(uc)
    if not hits:
        print("No regime triggered — recheck the use-case description.")
        return 0

    print(f"Regimes triggered: {len(hits)}")
    print("-" * 72)
    for t in hits:
        print(f"[{t.chapter}] {t.regime}")
        print(f"    reason: {t.reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Step 4 — Run the CLI

```bash
python3 triggers.py usecase.json
```

**Expected output** (exact wording may vary slightly if you edit the reason strings; the regime count and set must match):

```
Regimes triggered: 8
------------------------------------------------------------------------
[ch. 02] GDPR
    reason: EU data subjects in scope — Art. 5/6/9/17/22/25/32/35 checklist runs
[ch. 02] GDPR Art. 22
    reason: Solely automated decision with legal / similar-significant effect — human-intervention + contestation + meaningful-information surface
[ch. 04] CCPA / CPRA
    reason: California-resident personal information — rights set, GPC, sensitive-data limit-use
[ch. 04] CPPA ADMT
    reason: Significant decision via automated decisionmaking — pre-use notice, opt-out, access-to-ADMT-information, risk assessment
[ch. 04] State comprehensive privacy — US-VA
    reason: State-resident coverage above threshold — diff against CCPA baseline, most states require opt-in to sensitive data (shape delta vs. CCPA)
[ch. 05] HIPAA
    reason: PHI processed on behalf of a covered entity — BAA, minimum necessary, access + audit, de-identification path, breach-notification clock
[ch. 06] PIPL
    reason: PRC data subjects — consent primary (no legitimate interests), cross-border mechanism required, Art. 24 ADM refusal surface
[ch. 06] LGPD
    reason: Brazilian subjects — ANPD enforcement, Art. 20 human-review of solely-automated decisions, RIPD where high risk
```

## Step 5 — Add a test suite

Open `test_triggers.py` and paste:

```python
"""Trigger-rule tests. Run with: pytest -q test_triggers.py"""
import json

from triggers import evaluate


BASE_CASE = {
    "data_subject_regions": [],
    "data_classes": [],
    "sectors": [],
    "has_customer_relationship_in_scope_financial_institution": False,
    "service_directed_to_under_13": False,
    "actual_knowledge_users_under_13": False,
    "processes_education_records_of_covered_institution": False,
    "decision_shape": {
        "solely_automated": False,
        "legal_or_similar_significant_effect": False,
    },
}


def _case(**overrides):
    out = json.loads(json.dumps(BASE_CASE))
    for k, v in overrides.items():
        if isinstance(v, dict):
            out[k].update(v)
        else:
            out[k] = v
    return out


def _regimes(hits):
    return {t.regime for t in hits}


def test_empty_case_triggers_nothing():
    assert _regimes(evaluate(BASE_CASE)) == set()


def test_eu_only_triggers_gdpr_not_art_22_without_automated_decision():
    hits = evaluate(_case(data_subject_regions=["EU"]))
    assert "GDPR" in _regimes(hits)
    assert "GDPR Art. 22" not in _regimes(hits)


def test_eu_with_automated_decision_triggers_art_22():
    hits = evaluate(_case(
        data_subject_regions=["EU"],
        decision_shape={"solely_automated": True, "legal_or_similar_significant_effect": True},
    ))
    assert {"GDPR", "GDPR Art. 22"}.issubset(_regimes(hits))


def test_california_triggers_both_ccpa_and_admt_when_decision_in_scope():
    hits = evaluate(_case(
        data_subject_regions=["US-CA"],
        decision_shape={"solely_automated": True, "legal_or_similar_significant_effect": True},
    ))
    assert {"CCPA / CPRA", "CPPA ADMT"}.issubset(_regimes(hits))


def test_phi_without_health_provider_sector_does_not_fire_hipaa():
    # "health_notes" alone, no covered-entity sector relationship — ch. 05 warns
    # this is 'health-adjacent', not automatic HIPAA.
    hits = evaluate(_case(data_classes=["health_notes"]))
    assert "HIPAA" not in _regimes(hits)


def test_health_provider_plus_phi_fires_hipaa():
    hits = evaluate(_case(data_classes=["health_notes"], sectors=["health_provider"]))
    assert "HIPAA" in _regimes(hits)


def test_coppa_fires_on_either_directed_to_or_actual_knowledge():
    assert "COPPA" in _regimes(evaluate(_case(service_directed_to_under_13=True)))
    assert "COPPA" in _regimes(evaluate(_case(actual_knowledge_users_under_13=True)))


def test_pipl_pipeda_lgpd_each_fire_on_region():
    assert "PIPL" in _regimes(evaluate(_case(data_subject_regions=["CN"])))
    assert any(r.startswith("PIPEDA") for r in _regimes(evaluate(_case(data_subject_regions=["CA"]))))
    assert "LGPD" in _regimes(evaluate(_case(data_subject_regions=["BR"])))


def test_glba_requires_financial_institution_flag():
    assert "GLBA Safeguards Rule" not in _regimes(evaluate(_case(data_classes=["account_profile"])))
    assert "GLBA Safeguards Rule" in _regimes(evaluate(
        _case(has_customer_relationship_in_scope_financial_institution=True),
    ))


def test_state_matrix_row_appears_per_state():
    hits = evaluate(_case(data_subject_regions=["US-VA", "US-CO", "US-TX"]))
    state_hits = {t.regime for t in hits if t.regime.startswith("State comprehensive privacy")}
    assert len(state_hits) == 3
```

Run it:

```bash
pytest -q test_triggers.py
```

**Expected output:**

```
..........                                                               [100%]
10 passed in 0.0Xs
```

## Step 6 — Break the trigger set on purpose, then defend it

Pick one trigger in `triggers.py` and make it stricter or looser in a way you can defend from the chapters. Examples (choose one; do not do all):

- **Stricter.** Change the CPPA ADMT trigger to also fire when the use case tags a decision in the CPPA regulation's listed significant-decision domains (lending, housing, insurance, education, employment, healthcare, essential goods / services), not just the generic "legal or similar significant effect" flag. Add the extra field to `usecase.json` and a passing test. Cite chapter 04 "Scope" in a code comment.
- **Looser.** Follow chapter 05's "health-adjacent is a trap" note: if `health_notes` is in scope *without* a covered-entity sector, print a warning line about *state* health-privacy laws / FTC Act Section 5 / Washington MHMDA rather than a HIPAA trigger. (It should still not emit `HIPAA`.) Add a test covering the warning.
- **Compositional.** Add a `strictest_sensitive_data_default()` function that, given the regime set, returns the strictest sensitive-data rule in play (per chapter 04: CCPA = limit-use, most other state laws + PIPL = opt-in, GDPR = Art. 9 exception with safeguards). Add a test covering at least three regime combinations.

Run `pytest -q test_triggers.py` again and confirm green.

## Checkpoint

You pass this lab when **all four** of the following are true:

- [ ] `python3 triggers.py usecase.json` emits the eight-regime output in Step 4 (or your defended variant from Step 6).
- [ ] `pytest -q test_triggers.py` is green.
- [ ] You can state, without rereading chapter 05, why `health_notes` alone does **not** fire HIPAA and what *does* fire it (covered-entity sector relationship via BAA).
- [ ] You can state, without rereading chapter 02, why GDPR + GDPR Art. 22 are **two** triggers rather than one and what the second adds to the engineering surface (human-intervention / contestation / meaningful-information).

Keep the folder — the `evaluate()` shape is the skeleton you can grow into the state-matrix spreadsheet in `exercise-02` and the sector decision diagram in `exercise-03`.
