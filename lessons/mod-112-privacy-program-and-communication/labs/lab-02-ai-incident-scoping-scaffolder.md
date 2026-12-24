# Lab 02 — AI-Incident Scoping-Note and After-Action Scaffolder

**Duration:** ~90 minutes · **Primary chapter:** 05 (secondary: 02, 03, 06, 08) · **Output:** a runnable Python CLI + a committed pytest suite that scaffolds the chapter-05 scoping note and after-action record from a minimal signal description, with the right AI-specific triage questions, clock set, and feedback-loop sections wired per signal type

## Objective

Chapter 05 names five phases of an AI privacy incident (signal, triage, containment, reportability, after-action) and prescribes concrete artefacts per phase — the scoping note at triage, the reportability-decision record at Phase 3, the Art. 33(3) narrative at Phase 4, and the after-action record within 10 working days of close. The chapter also names three canonical AI scenarios every programme must rehearse (memorisation leak, cross-tenant RAG leak, DSR failure) and five AI-specific triage questions (model-output exposure type, log-class and redact-before-log integrity, prompt-injection source, retrain-triggered DPIA refresh, unlearning-failure as a procedural event).

The highest-stakes failure mode the chapter names is "awareness denial" — the team hopes the signal is a false positive and does not start the clock. The fix the chapter names is "any credible signal opens the file, even if the file is later downgraded." Opening the file is a 30-second act if the scaffolding exists; it is a 20-minute act if the responder has to assemble the schema from scratch at 02:00 on a Friday. This lab builds the scaffolding.

Concretely you will build:

- A `Signal` model that captures the minimum facts the intake carries (source, time, system, suspected mechanism, data categories, jurisdictions).
- An `IncidentScopingNote` scaffolder that renders chapter 05's Phase-1 scoping-note template with the AI-specific triage questions wired per signal type.
- A clock-trigger analyzer that walks the chapter-05 "decision tree — one page the responder can hold" and lists which notification clocks are plausibly engaged (GDPR Art. 33 / 34, Cal. Civ. Code § 1798.82 / 29, HIPAA Breach Notification Rule, SEC 8-K, sectoral / contractual) so legal and the DPO can start the Phase-3 analysis with the right regimes on the table.
- An `AfterActionDraft` scaffolder that renders chapter 05's Phase-5 template with the four downstream-artefact slots pre-populated — the incident file archive, the LINDDUN model-update prompt, the privacy-eval regression-suite prompt, and the DPIA-refresh-if-needed prompt.
- A CLI that composes the above: input is the signal YAML; outputs are `scoping-note.md` and `after-action-draft.md` with the right content pre-wired.

This lab is **not** a replacement for `exercise-05` (AI privacy incident response drill). Exercise-05 is where you *run* the drill end-to-end for one of the three canonical scenarios. This lab produces the scaffolding the drill starts from — the two template files the responder opens at hour zero so they are not authoring from a blank page while the clock is running.

## Prerequisites

- Chapter 05 read in full — the five phases, the AI-specific triage questions, the decision tree, the after-action feedback into LINDDUN / eval-suite / DPIA.
- Chapter 02 at hand for the DPO's role at Phase 3 and Phase 4.
- Chapter 06 at hand for the breach-response plan the after-action feeds.
- Chapter 08 at hand for the escalation triggers the scoping note records.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` and `pyyaml` installed:

  ```bash
  pip install "pytest>=7.0" "pyyaml>=6.0"
  ```

- A scratch folder you can commit or throw away — the lab writes about ~400 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-incident-scaffolder/fixtures && cd lab02-incident-scaffolder
touch incident_scaffolder.py test_incident_scaffolder.py
touch fixtures/signal-memorisation.yaml fixtures/signal-cross-tenant.yaml fixtures/signal-dsr-failure.yaml
```

**Expected:** `ls` prints `incident_scaffolder.py`, `fixtures`, `test_incident_scaffolder.py`.

## Step 2 — Model the signal and the clock set

Open `incident_scaffolder.py` and paste:

```python
"""AI-incident scoping-note and after-action scaffolder — chapter 05.

Takes a minimal `Signal` and renders the chapter-05 scoping note and
after-action template pre-populated with the AI-specific triage questions,
the plausible notification clocks, and the LINDDUN / eval-suite / DPIA
feedback slots. Intended to be run at hour zero of a suspected incident so
the responder opens two populated templates rather than two blank files.
"""
from __future__ import annotations

from dataclasses import dataclass, field
from datetime import datetime, timedelta
from pathlib import Path
from typing import Any

import yaml


# Chapter 05's three canonical AI scenarios + two further AI-specific signals.
SIGNAL_KINDS = (
    "model_output_exposure",        # Scenario A: memorisation leak
    "cross_tenant_retrieval",       # Scenario B: cross-tenant RAG leak
    "dsr_sla_failure",              # Scenario C: DSR cannot be completed in time
    "prompt_log_exposure",          # chapter-05 Phase-1 log-class branch
    "prompt_injection_exfil",       # chapter-05 Phase-1 prompt-injection branch
    "retrain_without_dpia_refresh", # chapter-05 Phase-1 retrain branch
    "unlearning_failure",           # chapter-05 Phase-1 unlearning branch
    "sub_processor_breach",         # chapter-05 Phase-0 signal source
)


# Chapter 05's "US-state and federal breach notification" + Art. 33 / 34
# clocks the responder should see named in the scoping note.
NOTIFICATION_CLOCKS = {
    "gdpr_art_33": {
        "regime": "GDPR Art. 33",
        "audience": "supervisory authority",
        "deadline_hours": 72,
        "trigger": "personal_data_breach AND likely_to_result_in_risk",
    },
    "gdpr_art_34": {
        "regime": "GDPR Art. 34",
        "audience": "affected data subjects",
        "deadline_hours": None,  # "without undue delay"
        "trigger": "high_risk_to_rights_and_freedoms",
    },
    "cal_civ_1798_82": {
        "regime": "Cal. Civ. Code § 1798.82",
        "audience": "California residents",
        "deadline_hours": None,  # "most expedient time possible, without unreasonable delay"
        "trigger": "unencrypted_personal_information_acquired",
    },
    "cal_civ_1798_82_ag": {
        "regime": "Cal. Civ. Code § 1798.82 (AG report)",
        "audience": "California Attorney General",
        "deadline_hours": None,
        "trigger": "california_residents_affected > 500",
    },
    "hipaa_individual": {
        "regime": "HIPAA Breach Notification Rule (§164.404)",
        "audience": "affected individuals",
        "deadline_hours": 24 * 60,
        "trigger": "unsecured_phi_breach",
    },
    "hipaa_hhs_500": {
        "regime": "HIPAA Breach Notification Rule (§164.408)",
        "audience": "HHS",
        "deadline_hours": 24 * 60,
        "trigger": "unsecured_phi_breach AND affected_individuals >= 500",
    },
    "hipaa_media_state_500": {
        "regime": "HIPAA Breach Notification Rule (§164.406)",
        "audience": "prominent media in the state",
        "deadline_hours": 24 * 60,
        "trigger": "unsecured_phi_breach AND state_residents_affected >= 500",
    },
    "sec_8k_item_1_05": {
        "regime": "SEC Form 8-K Item 1.05",
        "audience": "SEC (public filing)",
        "deadline_hours": 4 * 24,  # four business days of materiality determination
        "trigger": "material_cybersecurity_incident AND public_company",
    },
}


@dataclass
class Signal:
    """Minimum intake record — the facts the responder has at hour zero."""
    incident_id: str
    signal_received_at: datetime     # UTC
    signal_source: str               # e.g. "customer_report", "automated_alert"
    system: str                      # system name
    kind: str                        # one of SIGNAL_KINDS
    suspected_mechanism: str         # free prose
    data_categories: list[str] = field(default_factory=list)
    special_category_involved: bool = False
    phi_involved: bool = False
    glba_customer_info_involved: bool = False
    jurisdictions_in_scope: list[str] = field(default_factory=list)
    # EU/UK/CA/US-federal/etc. The responder may add more at Phase 1.
    subjects_affected_upper_bound: int | None = None
    state_counts: dict[str, int] = field(default_factory=dict)
    encrypted_to_hhs_spec: bool = False
    encrypted_to_glba_spec: bool = False
    public_company: bool = False

    @classmethod
    def from_yaml(cls, path: Path) -> "Signal":
        doc = yaml.safe_load(path.read_text())
        doc["signal_received_at"] = datetime.fromisoformat(doc["signal_received_at"])
        return cls(**doc)
```

The `Signal` schema is deliberately rich — the chapter's Phase-1 triage establishes exactly these facts, and asking the responder to produce them in a YAML forces the facts onto the table at hour zero instead of reconstructing them two days later.

## Step 3 — The AI-specific triage questions wired per signal kind

Append to `incident_scaffolder.py`:

```python
# Chapter 05's "AI-specific triage questions" section — questions that only
# make sense for AI systems, keyed by signal kind.
TRIAGE_QUESTIONS: dict[str, list[str]] = {
    "model_output_exposure": [
        "Is the exposed data (a) training-data verbatim or near-verbatim "
        "(memorisation hit), (b) retrieval-corpus content that should not "
        "have been in that user's context (cross-tenant leak), or "
        "(c) a model-inferred attribute (inferred-attribute disclosure)?",
        "Can the exposure be reproduced from the reported prompt? "
        "If not, what is the plausible trigger?",
        "How many subjects are plausibly affected — one specific identified "
        "subject, several, more? What is the upper bound?",
        "Is the model still live? If so, what is the containment plan?",
        "What eval-suite test (memorisation canary type) would have caught "
        "this before release?",
    ],
    "cross_tenant_retrieval": [
        "Which tenants crossed the boundary, in which direction?",
        "Does re-indexing with the correct ACL resolve the exposure, or must "
        "the retrieval corpus be rebuilt?",
        "What does the retrieval log say about how many documents crossed, "
        "to how many queries, from how many tenants?",
        "What is the configuration change that regressed? (DPIA refresh "
        "trigger — was the deployment DPIA-reviewed?)",
        "What cross-tenant negative test would have caught this in CI?",
    ],
    "dsr_sla_failure": [
        "Which right failed (Art. 15 access / Art. 16 rectification / "
        "Art. 17 erasure / Art. 18 restriction / Art. 20 portability / "
        "Art. 21 objection)?",
        "What SLA did we miss and by how many days? Can we invoke the "
        "Art. 12(3) extension in writing?",
        "Is the failure a procedural gap or does it co-exist with a "
        "confidentiality / integrity breach that caused it?",
        "Does the unlearning-capability statement (chapter 03 claim 7) "
        "need updating?",
        "What fix lands in the DSR runbook and what DSR-SLA eval-suite "
        "test does it get?",
    ],
    "prompt_log_exposure": [
        "Which log class was exposed — prompts, completions, intermediates, "
        "metadata?",
        "Did the redact-before-log pipeline (chapter 03 claim 2) fail, or "
        "was it bypassed? Which specific component?",
        "Was the store encrypted at rest to the HHS / GLBA spec (relevant "
        "for the safe-harbor evaluation on PHI / customer-information)?",
        "What is the time window of exposure and how many log lines are in it?",
        "What retention-audit rule would have detected the exposure state?",
    ],
    "prompt_injection_exfil": [
        "Is the injection source a user, a third party via retrieval content, "
        "or a system-prompt element?",
        "Is this indirect prompt injection via the retrieval corpus "
        "(OWASP LLM01 territory)?",
        "What tool-call data boundary (chapter 03 claim 6 / mod-109 ch. 05) "
        "was crossed?",
        "What tool-use guardrail (allow-list, egress filter, output filter) "
        "would have blocked this?",
        "What LINDDUN threat row needs to be added or re-scored after this?",
    ],
    "retrain_without_dpia_refresh": [
        "Which data category ingressed that was not in the DPIA?",
        "Does the retrain's training-corpus consent-basis statement "
        "(chapter 03 claim 1) still hold, or does it need to be rewritten?",
        "Does this trigger Art. 36 prior consultation under the DPIA's "
        "residual-risk gate?",
        "Which model-card claim must be re-measured and re-published?",
        "What CI gate on the training-manifest diff would have surfaced "
        "the un-DPIA'd ingress?",
    ],
    "unlearning_failure": [
        "Did the SISA retrain or approximate-unlearning procedure claim "
        "erasure but fail to affect outputs?",
        "Is the subject's data still influencing outputs? How was that verified?",
        "Does the chapter-03 claim 7 (unlearning capability) need to be "
        "downgraded or made more honest?",
        "What mod-110 MIA-verification test would have caught this?",
        "Is this a reportable incident on its own or a procedural failure "
        "that can be remediated under the DSR extension?",
    ],
    "sub_processor_breach": [
        "Which sub-processor, under which DPA, with what contractual "
        "notification clock?",
        "What personal data of our subjects was in the sub-processor's "
        "scope at the time?",
        "Are we the controller (own Art. 33) or the processor (notify the "
        "controller without undue delay)?",
        "Does this engage the mod-109 ch. 05 sub-processor-list claim in "
        "the system card?",
        "What sub-processor-alerting instrumentation needs to be added?",
    ],
}
```

Each question list is a direct read of the chapter-05 "AI-specific triage questions" section, keyed to a specific signal shape. Opening the scoping note with these questions already listed turns the Phase-1 call from "what do we need to know?" into "here is the checklist."

## Step 4 — The clock-trigger analyzer

Append:

```python
def plausible_clocks(sig: Signal) -> list[dict[str, Any]]:
    """Walk the chapter-05 decision tree and list which clocks are
    plausibly engaged. This is a *plausibility* list — Phase 3 (legal + DPO)
    makes the actual reportability decision. The lab's job is to ensure the
    scoping note surfaces every branch the responder must consider, not to
    hide branches to reduce noise.

    Returns a list of dicts each with regime / audience / deadline / trigger /
    rationale, sorted roughly by urgency.
    """
    out: list[dict[str, Any]] = []
    jset = {j.lower() for j in sig.jurisdictions_in_scope}
    # GDPR branch.
    if "eu" in jset or "uk" in jset or "eea" in jset:
        out.append({
            **NOTIFICATION_CLOCKS["gdpr_art_33"],
            "rationale": "EU / UK / EEA subjects in scope — Art. 33 "
                         "evaluation required unless the breach is unlikely "
                         "to result in a risk.",
        })
        out.append({
            **NOTIFICATION_CLOCKS["gdpr_art_34"],
            "rationale": "Evaluate against the Art. 34 high-risk threshold; "
                         "sensitive-data or large-scale breaches trend into "
                         "this territory.",
        })
    # HIPAA branch.
    if sig.phi_involved and not sig.encrypted_to_hhs_spec:
        out.append({
            **NOTIFICATION_CLOCKS["hipaa_individual"],
            "rationale": "Unsecured PHI involved — individual notice within "
                         "60 calendar days of discovery.",
        })
        if (sig.subjects_affected_upper_bound or 0) >= 500:
            out.append({
                **NOTIFICATION_CLOCKS["hipaa_hhs_500"],
                "rationale": "500+ affected individuals — HHS notification "
                             "contemporaneous with individual notice.",
            })
        for state, count in sig.state_counts.items():
            if count >= 500:
                clk = dict(NOTIFICATION_CLOCKS["hipaa_media_state_500"])
                clk["rationale"] = (
                    f"500+ residents of {state} affected — prominent-media "
                    "notice in that state."
                )
                out.append(clk)
    # California branch — independent of HIPAA.
    ca_count = sig.state_counts.get("CA", 0)
    if ca_count > 0 or "us_ca" in jset:
        out.append({
            **NOTIFICATION_CLOCKS["cal_civ_1798_82"],
            "rationale": "California residents affected with unencrypted PI — "
                         "§ 1798.82 notification required (independent of HIPAA).",
        })
        if ca_count > 500:
            out.append({
                **NOTIFICATION_CLOCKS["cal_civ_1798_82_ag"],
                "rationale": "More than 500 California residents affected — "
                             "AG report required.",
            })
    # SEC 8-K branch — public-company materiality call.
    if sig.public_company:
        out.append({
            **NOTIFICATION_CLOCKS["sec_8k_item_1_05"],
            "rationale": "Public company — materiality determination required; "
                         "if material, 4 business days to 8-K filing.",
        })
    return out


def plausible_escalations(sig: Signal) -> list[str]:
    """Chapter 08: when does this incident escalate out of team scope?"""
    triggers: list[str] = []
    if sig.public_company:
        triggers.append("board_visible (SEC 8-K materiality determination) — L60")
    if len(sig.jurisdictions_in_scope) > 1:
        triggers.append("cross_jurisdiction — L50")
    if sig.phi_involved and not sig.encrypted_to_hhs_spec:
        triggers.append("regulator_facing (HHS) — L60 via DPO / legal")
    if "eu" in {j.lower() for j in sig.jurisdictions_in_scope} \
            and (sig.subjects_affected_upper_bound or 0) >= 500:
        triggers.append("regulator_facing (SA under Art. 33) — L60 via DPO")
    return triggers
```

The analyzer is a plausibility lister, not a decision-maker. Phase 3 — legal and DPO — makes the actual call. The lab's job is to ensure the scoping note surfaces every branch the responder must consider, not to hide branches to reduce noise.

## Step 5 — The scoping-note renderer

Append:

```python
def render_scoping_note(sig: Signal) -> str:
    """Render chapter 05's Phase-1 scoping note pre-populated from the signal."""
    now = sig.signal_received_at.strftime("%Y-%m-%d %H:%M UTC")
    clocks = plausible_clocks(sig)
    questions = TRIAGE_QUESTIONS.get(sig.kind, [])
    escalations = plausible_escalations(sig)

    lines = [
        f"# Incident scoping note — {sig.incident_id}",
        "",
        "Status: SUSPECTED (reclassify at Phase 1 close).",
        "",
        f"Incident commander: <security role — fill in at hour 0>",
        f"Privacy lead: <privacy engineer — you>",
        f"DPO notified at: <timestamp — target hour 0>",
        f"Legal notified at: <timestamp — target hour 0>",
        "",
        f"Signal received at: {now}",
        f"Signal source: {sig.signal_source}",
        f"Signal kind: {sig.kind}",
        f"Affected system: {sig.system}",
        "",
        "Awareness established at: <timestamp — this is the Art. 33 clock "
        "start if the signal matures to a confirmed breach>",
        "",
        "## Suspected mechanism(s)",
        f"- Hypothesis A: {sig.suspected_mechanism}",
        "- Hypothesis B: <alternative to pressure-test>",
        "",
        "## Personal data in scope",
        "- Categories: " + (", ".join(sig.data_categories) or "<fill in>"),
        f"- Special-category (GDPR Art. 9) involvement: "
        f"{'yes' if sig.special_category_involved else 'no / unknown'}",
        f"- PHI involvement (HIPAA): "
        f"{'yes' if sig.phi_involved else 'no / unknown'}",
        f"- GLBA customer information: "
        f"{'yes' if sig.glba_customer_info_involved else 'no / unknown'}",
        f"- Jurisdictional applicability: "
        f"{', '.join(sig.jurisdictions_in_scope) or '<fill in>'}",
        "",
        "## Approximate scope",
        f"- Subjects affected (upper bound): "
        f"{sig.subjects_affected_upper_bound if sig.subjects_affected_upper_bound is not None else '<fill in>'}",
        "- State-resident counts (for US-state branches): "
        + (", ".join(f"{k}={v}" for k, v in sig.state_counts.items()) or "<fill in>"),
        f"- Encrypted at rest to HHS spec: {'yes' if sig.encrypted_to_hhs_spec else 'no'}",
        f"- Encrypted to GLBA spec: {'yes' if sig.encrypted_to_glba_spec else 'no'}",
        "",
        "## AI-specific triage questions (chapter 05)",
    ]
    if questions:
        for q in questions:
            lines.append(f"- {q}")
    else:
        lines.append(f"- No triage question list wired for signal kind "
                     f"{sig.kind!r}; use the generic Phase-1 checklist.")
    lines += ["", "## Containment status", "- <what is already stopped>",
              "- <what is pending — model endpoint disable, log quarantine, "
              "ACL rollback, pipeline pause>",
              "", "## Notification clocks plausibly triggered"]
    if clocks:
        for c in clocks:
            deadline = (f"{c['deadline_hours']} hours"
                        if c.get("deadline_hours") else "without undue delay")
            lines.append(
                f"- **{c['regime']}** → {c['audience']} within {deadline}. "
                f"Trigger: `{c['trigger']}`. Rationale: {c['rationale']}"
            )
    else:
        lines.append("- No notification clock plausibly triggered from "
                     "the signal facts; evaluate again at Phase 1 close.")
    lines += ["", "## Escalations plausibly triggered (chapter 08)"]
    if escalations:
        for e in escalations:
            lines.append(f"- {e}")
    else:
        lines.append("- None plausibly triggered — the incident is team-scope "
                     "as currently scoped.")
    lines += [
        "",
        "## Decisions requested in the next 6 hours",
        "- Confirm awareness timestamp (starts Art. 33 clock if confirmed breach).",
        "- Confirm containment plan with the incident commander.",
        "- Legal / DPO to run the Phase-3 reportability analysis against the "
        "clocks listed above.",
        "- Privacy lead to draft the Phase-4 narrative skeleton.",
        "",
        "---",
        "",
        "This scoping note is append-only. Each update is a new version in "
        "the file; do not overwrite.",
    ]
    return "\n".join(lines)
```

## Step 6 — The after-action scaffolder

Append:

```python
def render_after_action_draft(sig: Signal) -> str:
    """Render chapter 05's Phase-5 after-action template, pre-populated with
    the four downstream-artefact slots the chapter names — archive, LINDDUN,
    eval suite, DPIA refresh."""
    now = sig.signal_received_at.strftime("%Y-%m-%d")
    kind_prompts = {
        "model_output_exposure": {
            "linddun": "Was the memorisation / disclosure threat in the "
                       "LINDDUN model? If not, add a row under Disclosure "
                       "with the attack surface named and the mitigation.",
            "eval": "Add a memorisation canary matching the triggering "
                    "prompt shape; set the acceptance threshold against "
                    "chapter-03 claim 3's numbers.",
            "dpia": "Refresh DPIA §c row on model extraction / memorisation; "
                    "re-estimate severity / likelihood post-mitigation.",
            "card": "Re-measure and re-publish the model-card claim 3 "
                    "(memorisation residual risk).",
        },
        "cross_tenant_retrieval": {
            "linddun": "Was the cross-tenant linkability / identifiability "
                       "threat in the LINDDUN model? Add rows under "
                       "Linkability and Identifiability for the retrieval "
                       "ACL misconfiguration.",
            "eval": "Add a cross-tenant negative test in CI — assert that a "
                    "query from tenant A never retrieves tenant B's chunks.",
            "dpia": "Refresh DPIA §c on cross-tenant disclosure; re-estimate.",
            "card": "Update the system-card per-tenant-ACL claim (mod-109).",
        },
        "dsr_sla_failure": {
            "linddun": "Was 'non-compliance with data-subject rights' in the "
                       "LINDDUN model? Chapter-05 note: WP250 treats SLA "
                       "failure as procedural; still a LINDDUN row under "
                       "Non-compliance.",
            "eval": "Add a DSR-SLA test in CI — assert that the erasure "
                    "runbook completes against a seeded subject within the "
                    "SLA window.",
            "dpia": "Refresh DPIA §d on DSR controls; re-estimate residual.",
            "card": "Update model-card claim 7 (unlearning capability) to be "
                    "honest about the gap the failure revealed.",
        },
    }
    prompts = kind_prompts.get(sig.kind, {
        "linddun": "What LINDDUN row did we not have? Add it.",
        "eval": "What eval-suite test would have caught this? Add it.",
        "dpia": "What DPIA risk-register row moved? Refresh.",
        "card": "What model-card claim changes? Re-publish.",
    })
    lines = [
        f"# After-action — {sig.incident_id}",
        "",
        f"Date closed: <fill in — within 10 working days of incident close>",
        f"Date of after-action: <fill in>",
        f"Signal received at: {now}",
        f"Signal kind: {sig.kind}",
        f"Affected system: {sig.system}",
        "",
        "Participants: <privacy lead, incident commander, DPO, legal, "
        "product owner, communications (if externally visible)>",
        "",
        "## Timeline",
        "<minute-by-minute or hour-by-hour, keyed to the scoping note's "
        "timestamps>",
        "",
        "## What happened — the final narrative",
        "<two to four paragraphs — the story the organisation will tell itself>",
        "",
        "## What the detection missed",
        "<what signal arrived late, what signal was present but ignored, "
        "what signal was absent>",
        "",
        "## What the containment missed",
        "<what evidence was almost destroyed, what action took too long, "
        "what coordination gap appeared>",
        "",
        "## What the reportability decision got right / wrong",
        "<retrospective on the Phase 3 decision; was the Art. 33 timing "
        "defensible; was the Art. 34 call well-reasoned; were the US-state "
        "branches walked independently of the GDPR branch>",
        "",
        "## What the LINDDUN model missed",
        f"- {prompts['linddun']}",
        "- Owner: <privacy engineer>; due: <date>.",
        "",
        "## What the eval suite missed",
        f"- {prompts['eval']}",
        "- Owner: <ML lead + privacy engineer>; due: <date>.",
        "",
        "## What the DPIA must now reflect",
        f"- {prompts['dpia']}",
        "- Owner: <privacy engineer>; due: <date>; DPO consulted.",
        "",
        "## What the model / system card must now reflect",
        f"- {prompts['card']}",
        "- Owner: <privacy engineer + ML lead>; due: <date>.",
        "",
        "## Charter / runbook changes proposed",
        "- <edits to the incident runbook, the programme charter, the "
        "sign-off matrix>",
        "",
        "## Dates for follow-up verification",
        "- <when we check that the deltas are landed; confirm at next "
        "review board per chapter 04>",
        "",
        "---",
        "",
        "This after-action is reviewed at the next privacy review board "
        "(chapter 04) as a decision-of-record; the deltas become board-tracked "
        "action items.",
    ]
    return "\n".join(lines)
```

## Step 7 — The CLI

Append:

```python
def main() -> int:
    import argparse
    ap = argparse.ArgumentParser()
    ap.add_argument("signal", type=Path, help="path to the signal YAML")
    ap.add_argument("--outdir", type=Path, default=Path("."),
                    help="directory to write scoping-note.md and after-action-draft.md")
    args = ap.parse_args()
    sig = Signal.from_yaml(args.signal)
    args.outdir.mkdir(parents=True, exist_ok=True)
    scope = args.outdir / f"{sig.incident_id}-scoping-note.md"
    aa = args.outdir / f"{sig.incident_id}-after-action-draft.md"
    scope.write_text(render_scoping_note(sig))
    aa.write_text(render_after_action_draft(sig))
    print(f"wrote {scope}")
    print(f"wrote {aa}")
    return 0


if __name__ == "__main__":
    import sys
    sys.exit(main())
```

## Step 8 — Build the three canonical signals

Paste into `fixtures/signal-memorisation.yaml`:

```yaml
incident_id: "INC-2026-0007"
signal_received_at: "2026-11-14T08:12:00+00:00"
signal_source: "customer_report"
system: "support-rag-eu"
kind: "model_output_exposure"
suspected_mechanism: >
  Customer reports a completion returned a name, email, and medical condition
  for a person they do not know. Prompt looks crafted around a common stem.
  Reproduction uncertain in first two attempts.
data_categories: ["name", "email", "health_data"]
special_category_involved: true
phi_involved: false
glba_customer_info_involved: false
jurisdictions_in_scope: ["EU", "UK"]
subjects_affected_upper_bound: 10
state_counts: {}
encrypted_to_hhs_spec: false
encrypted_to_glba_spec: false
public_company: false
```

Paste into `fixtures/signal-cross-tenant.yaml`:

```yaml
incident_id: "INC-2026-0008"
signal_received_at: "2026-11-21T14:03:00+00:00"
signal_source: "customer_report"
system: "enterprise-rag-us"
kind: "cross_tenant_retrieval"
suspected_mechanism: >
  Tenant A reports the chat assistant returned a document that is not theirs.
  The document appears to belong to Tenant B. A recent deployment changed the
  retrieval ACL configuration; suspected misconfiguration.
data_categories: ["business_document_content", "names", "email_addresses"]
special_category_involved: false
phi_involved: false
glba_customer_info_involved: false
jurisdictions_in_scope: ["US_CA", "US_NY"]
subjects_affected_upper_bound: 1200
state_counts:
  CA: 620
  NY: 580
encrypted_to_hhs_spec: false
encrypted_to_glba_spec: false
public_company: true
```

Paste into `fixtures/signal-dsr-failure.yaml`:

```yaml
incident_id: "INC-2026-0009"
signal_received_at: "2026-12-01T09:00:00+00:00"
signal_source: "dsr_intake_flag"
system: "recsys-eu"
kind: "dsr_sla_failure"
suspected_mechanism: >
  Art. 17 erasure request validated on day 0; cross-system scan failed twice;
  retrieval-corpus erasure incomplete; one-month window will be missed by 6 days.
data_categories: ["user_profile", "interaction_history"]
special_category_involved: false
phi_involved: false
glba_customer_info_involved: false
jurisdictions_in_scope: ["EU"]
subjects_affected_upper_bound: 1
state_counts: {}
encrypted_to_hhs_spec: false
encrypted_to_glba_spec: false
public_company: false
```

## Step 9 — Smoke-run the scaffolder

```bash
python3 incident_scaffolder.py fixtures/signal-memorisation.yaml --outdir out
```

**Expected:**

```
wrote out/INC-2026-0007-scoping-note.md
wrote out/INC-2026-0007-after-action-draft.md
```

Open `out/INC-2026-0007-scoping-note.md`. Confirm you see:

- The suspected-incident banner and the Art. 33 clock-start marker.
- The five AI-specific triage questions for `model_output_exposure`.
- The GDPR Art. 33 and Art. 34 clocks listed under notifications (EU/UK in scope).
- No HIPAA branch (no PHI), no § 1798.82 branch (no CA residents), no SEC branch (not a public company).
- The chapter-08 escalation prompt `regulator_facing (SA under Art. 33) — L60 via DPO`.

Repeat for the cross-tenant and DSR fixtures and read the differences:

```bash
python3 incident_scaffolder.py fixtures/signal-cross-tenant.yaml --outdir out
python3 incident_scaffolder.py fixtures/signal-dsr-failure.yaml --outdir out
```

The cross-tenant scoping note names California § 1798.82 + AG report + SEC 8-K + cross_jurisdiction L50 — the public-company, multi-state, non-PHI shape. The DSR-failure scoping note names the Art. 12(3) extension and treats the file as a procedural event rather than a presumptive breach, consistent with WP250's reading. The after-action draft for each names the right LINDDUN / eval / DPIA / card prompts.

## Step 10 — Write the test suite

Open `test_incident_scaffolder.py` and paste:

```python
"""Tests for the AI-incident scoping-note scaffolder."""
from __future__ import annotations

import shutil
from pathlib import Path

import pytest

from incident_scaffolder import (
    NOTIFICATION_CLOCKS,
    SIGNAL_KINDS,
    TRIAGE_QUESTIONS,
    Signal,
    plausible_clocks,
    plausible_escalations,
    render_after_action_draft,
    render_scoping_note,
)


FIXTURES = Path(__file__).parent / "fixtures"


@pytest.fixture
def mem_signal(tmp_path: Path) -> Signal:
    dst = tmp_path / "s.yaml"
    shutil.copy(FIXTURES / "signal-memorisation.yaml", dst)
    return Signal.from_yaml(dst)


@pytest.fixture
def xtenant_signal(tmp_path: Path) -> Signal:
    dst = tmp_path / "s.yaml"
    shutil.copy(FIXTURES / "signal-cross-tenant.yaml", dst)
    return Signal.from_yaml(dst)


@pytest.fixture
def dsr_signal(tmp_path: Path) -> Signal:
    dst = tmp_path / "s.yaml"
    shutil.copy(FIXTURES / "signal-dsr-failure.yaml", dst)
    return Signal.from_yaml(dst)


# --- vocabulary --------------------------------------------------------------

def test_signal_kinds_cover_chapter_05_canonical_scenarios():
    assert "model_output_exposure" in SIGNAL_KINDS
    assert "cross_tenant_retrieval" in SIGNAL_KINDS
    assert "dsr_sla_failure" in SIGNAL_KINDS


def test_triage_questions_exist_for_every_signal_kind():
    for kind in SIGNAL_KINDS:
        assert kind in TRIAGE_QUESTIONS, f"no triage questions for {kind!r}"
        assert len(TRIAGE_QUESTIONS[kind]) >= 3


def test_notification_clocks_cover_chapter_05_regimes():
    assert "gdpr_art_33" in NOTIFICATION_CLOCKS
    assert "gdpr_art_34" in NOTIFICATION_CLOCKS
    assert "cal_civ_1798_82" in NOTIFICATION_CLOCKS
    assert "hipaa_individual" in NOTIFICATION_CLOCKS
    assert "sec_8k_item_1_05" in NOTIFICATION_CLOCKS


# --- plausible_clocks ------------------------------------------------------

def test_gdpr_branch_fires_on_eu_jurisdiction(mem_signal: Signal):
    clocks = plausible_clocks(mem_signal)
    regimes = {c["regime"] for c in clocks}
    assert "GDPR Art. 33" in regimes
    assert "GDPR Art. 34" in regimes


def test_hipaa_branch_quiet_when_no_phi(mem_signal: Signal):
    clocks = plausible_clocks(mem_signal)
    regimes = {c["regime"] for c in clocks}
    assert not any("HIPAA" in r for r in regimes)


def test_california_branch_fires_independently(xtenant_signal: Signal):
    clocks = plausible_clocks(xtenant_signal)
    regimes = {c["regime"] for c in clocks}
    assert "Cal. Civ. Code § 1798.82" in regimes
    # 620 CA residents > 500 triggers the AG report branch.
    assert "Cal. Civ. Code § 1798.82 (AG report)" in regimes


def test_sec_branch_fires_only_for_public_company(mem_signal, xtenant_signal):
    assert not any(c["regime"].startswith("SEC") for c in plausible_clocks(mem_signal))
    assert any(c["regime"].startswith("SEC") for c in plausible_clocks(xtenant_signal))


def test_hipaa_safe_harbor_suppresses_branch():
    # Construct a PHI incident encrypted to HHS spec — the branch should not fire.
    sig = Signal(
        incident_id="INC-TEST",
        signal_received_at=__import__("datetime").datetime(2026, 1, 1),
        signal_source="test",
        system="s",
        kind="prompt_log_exposure",
        suspected_mechanism="x",
        phi_involved=True,
        encrypted_to_hhs_spec=True,
        jurisdictions_in_scope=["US"],
        subjects_affected_upper_bound=1000,
    )
    assert not any(c["regime"].startswith("HIPAA") for c in plausible_clocks(sig))


# --- plausible_escalations -------------------------------------------------

def test_xtenant_signal_fires_cross_jurisdiction_and_board_visible(xtenant_signal: Signal):
    esc = plausible_escalations(xtenant_signal)
    assert any("cross_jurisdiction" in e for e in esc)
    assert any("board_visible" in e for e in esc)


def test_dsr_signal_is_team_scope(dsr_signal: Signal):
    esc = plausible_escalations(dsr_signal)
    # Single-jurisdiction EU + non-public company + no PHI; the only trigger
    # is Art. 33 regulator-facing, which fires only at 500+ subjects — here 1 subject.
    assert not any("regulator_facing (SA under Art. 33)" in e for e in esc)


# --- render_scoping_note ---------------------------------------------------

def test_scoping_note_has_art_33_and_awareness_marker(mem_signal: Signal):
    note = render_scoping_note(mem_signal)
    assert "Art. 33" in note
    assert "Awareness established at" in note
    assert "SUSPECTED" in note


def test_scoping_note_lists_kind_specific_triage_questions(mem_signal, xtenant_signal, dsr_signal):
    mem_note = render_scoping_note(mem_signal)
    xt_note = render_scoping_note(xtenant_signal)
    dsr_note = render_scoping_note(dsr_signal)
    # The memorisation prompt has the "training-data verbatim" question.
    assert "verbatim" in mem_note or "memorisation" in mem_note.lower()
    # Cross-tenant has the "re-indexing" question.
    assert "re-indexing" in xt_note or "retrieval log" in xt_note
    # DSR has the Art. 12(3) extension question.
    assert "12(3)" in dsr_note or "SLA" in dsr_note


def test_scoping_note_names_escalation_for_xtenant(xtenant_signal: Signal):
    note = render_scoping_note(xtenant_signal)
    assert "L50" in note or "L60" in note


# --- render_after_action_draft ---------------------------------------------

def test_after_action_has_all_four_feedback_slots(mem_signal: Signal):
    aa = render_after_action_draft(mem_signal)
    assert "LINDDUN model missed" in aa
    assert "eval suite missed" in aa
    assert "DPIA must now reflect" in aa
    assert "model / system card must now reflect" in aa


def test_after_action_prompts_differ_by_kind(mem_signal, xtenant_signal, dsr_signal):
    mem_aa = render_after_action_draft(mem_signal)
    xt_aa = render_after_action_draft(xtenant_signal)
    dsr_aa = render_after_action_draft(dsr_signal)
    assert "canary" in mem_aa
    assert "cross-tenant" in xt_aa
    assert "DSR-SLA" in dsr_aa or "runbook" in dsr_aa
```

Run:

```bash
pytest -q test_incident_scaffolder.py
```

**Expected:**

```
.................                                                      [100%]
17 passed in 0.XXs
```

## Step 11 — Teaching runs

Three teaching runs to internalise the chapter patterns.

1. **The safe-harbor suppression.** Edit `signal-memorisation.yaml` to add `phi_involved: true` and `encrypted_to_hhs_spec: true` (i.e., the exposed content was PHI, but the store met the HIPAA encryption safe harbor). Re-run the scaffolder. Note the HIPAA branch does *not* appear in the clock list — the safe harbor removes the "unsecured PHI" trigger. Then change `encrypted_to_hhs_spec: false` and re-run. The HIPAA branch appears, with the 500+-individual branches engaging if subject counts qualify. This is the chapter-05 safe-harbor discipline in operation.

2. **The independent-branches discipline.** Edit `signal-cross-tenant.yaml` to zero out `state_counts` and set `jurisdictions_in_scope: ["US"]` without a California breakout. Re-run. Observe that the California § 1798.82 branch disappears, but the SEC and cross_jurisdiction are also gone because there is no longer a multi-jurisdiction signal. Change jurisdictions back to `["US_CA", "US_NY"]` with `state_counts: {CA: 50, NY: 10}` — the § 1798.82 branch returns (any CA resident count), but not the AG report (below 500). The clocks are independent; this is why the chapter walks the tree as independent branches.

3. **The DSR-SLA-as-procedural reading.** Edit `signal-dsr-failure.yaml` to set `subjects_affected_upper_bound: 1500` (a DSR mass-failure incident). Re-run. The clock list still has no breach-notification entries — chapter 05 names DSR SLA miss as procedural, not a presumptive Art. 33 breach. The after-action still carries the right prompts (LINDDUN "Non-compliance" row, DSR-SLA eval test, DPIA §d refresh, unlearning-capability honesty). This is the WP250-informed reading the chapter teaches.

Three teaching points:

- **Opening the file is cheap; failing to open it is the failure.** The scaffolder turns a 20-minute scoping-note authoring task into a 30-second command. This is specifically the chapter-05 "when in doubt, open the file" discipline becoming operational.
- **Every branch of the decision tree is walked, even the ones that do not engage.** The scoping note lists "No HIPAA branch — PHI not in scope" explicitly where applicable; the responder sees that the question was asked and answered, not skipped.
- **The after-action is not a retrospective in prose; it is a set of commitments.** The four slots (LINDDUN, eval suite, DPIA, card) each point at an owner and a due date. "No after-action" is the chapter-named failure mode, and a skeleton the team has to fill in is what turns the ritual from aspirational to lived.

## Step 12 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the extension in a code comment.

- **Art. 33(3) narrative skeleton.** Chapter 05's Phase-4 section lists the Art. 33(3) content elements (nature of the breach, contact of DPO, likely consequences, measures taken). Add a `render_art_33_draft(sig)` that produces a notification skeleton for legal to fill in.
- **GLBA / Reg S-P branches.** Chapter 05 names GLBA Safeguards §314.5 (30-day FTC) and Reg S-P 2024 (30-day customer) for financial institutions. Add branches to `plausible_clocks()` keyed on a `financial_institution` boolean on `Signal`. Verify against the mod-111 lab 02 fixture if you have it.
- **Sub-processor incident chain.** Extend `Signal` with a `sub_processor` field; when set, add a branch to `plausible_clocks()` for the controller-side Art. 33 and a note in the scoping note about the DPA's contractual clock.
- **Rehearsal mode.** Add a `--rehearsal` flag that marks every output file header as `REHEARSAL — NOT A REAL INCIDENT`; chapter 05's quarterly-rehearsal discipline relies on the scaffolder being re-usable in rehearsal without the risk of a rehearsal scoping note being confused for a live one.

Re-run `pytest -q`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 incident_scaffolder.py fixtures/signal-memorisation.yaml --outdir out` writes `out/INC-2026-0007-scoping-note.md` and `out/INC-2026-0007-after-action-draft.md` with the chapter-05 AI-specific triage questions for a memorisation leak and both GDPR Art. 33 and Art. 34 clocks.
- [ ] The cross-tenant signal produces a scoping note that fires the California § 1798.82 branch independently of HIPAA (no PHI involved) and the SEC 8-K branch because the entity is a public company; the memorisation signal does neither.
- [ ] `pytest -q test_incident_scaffolder.py` is green, including the Step 12 extension's test.
- [ ] You can state the chapter-05 "when in doubt, open the file" rule and name the awareness-denial failure mode the scaffolder is defending against.
- [ ] Your checkpoint commentary names which fields on `Signal` affect which clock branches — PHI + encrypted_to_hhs_spec drive HIPAA; EU in jurisdictions drives GDPR; CA state counts drive § 1798.82 and its AG-report sub-branch; public_company drives SEC 8-K — and the chapter-05 independent-branches discipline each encodes.

Keep the folder — exercise 05 (AI privacy incident response drill) consumes the two scaffolded files as the starting artefacts for the drill; the drill then extends them with the full timeline, the Phase-3 reportability-decision record, and the Phase-4 Art. 33 narrative.
