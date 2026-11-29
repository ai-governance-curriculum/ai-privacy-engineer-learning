# Lab 02 — LINDDUN × PRAM Register Validator and Prioritiser

**Duration:** ~90 minutes · **Primary chapters:** 03, 04, 05, 06, 07 · **Output:** a runnable Python CLI + a committed pytest suite

## Objective

Build a small tool that reads a LINDDUN threat register (the shape chapter 04's workshop produces) overlaid with PRAM scores (the shape chapter 06 produces) and misuse-persona routing (the shape chapter 07 produces), and does three things:

1. **Validates the completeness matrix** — every (DFD element × 7 LINDDUN categories) cell has either a threat ID or an explicit `N/A — reason`. Chapter 03 end-matter and chapter 05 step 2 are the source.
2. **Scores and ranks threats** — computes an inherent and residual priority with the chapter-06 anchor rule (likelihood is the system *as designed and operated today*, not after planned controls). Prints a top-N triage list.
3. **Catches routing anti-patterns** — chapter 07's "everything to DP" and "everything to redaction" flags, plus a persona check (every in-scope threat has at least one `primary` persona).

The point is muscle memory for the integrity checks you would otherwise run by eye on a register that may have 60+ rows. You'll reach for a tool like this before every DPIA handoff.

This lab is **not** a replacement for `exercise-02` (which produces the register), `exercise-04` (which produces the PRAM overlay and the anchor scheme), or `exercise-05` (which attaches personas and control-family routing). Those exercises are the written artifacts; this lab is the pre-flight check you run against them.

## Prerequisites

- Chapters 03 (seven LINDDUN categories) and 04 (GO workshop) read.
- Chapter 05 (MAESTRO completeness matrix) read — you'll enforce the "no blank cells" rule here.
- Chapter 06 (NIST PRAM overlay) read — the inherent-vs-residual rule is the key anchor.
- Chapter 07 (misuse personas + routing) read — you'll enforce the routing anti-pattern catch.
- Python 3.10+ with `pytest` available.
- Lab 01 finished is useful but not required.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-linddun-pram-register/fixtures && cd lab02-linddun-pram-register
touch register.py test_register.py
```

**Expected:** `ls` prints `fixtures`, `register.py`, `test_register.py`.

## Step 2 — Shape the register as JSON

The register is a single JSON file with four top-level keys: the DFD element list, the seven LINDDUN categories (constants), the threat rows, and an explicit `na_matrix` for every (element, category) cell that is intentionally empty.

Create `fixtures/register.json`:

```json
{
  "system": "tenant-scoped-rag-support-assistant",
  "version": "2026-11-29",
  "elements": [
    "semantic_cache",
    "prompt_log_raw",
    "model_weights_ft",
    "retrieval_corpus",
    "telemetry"
  ],
  "threats": [
    {
      "id": "T-001",
      "element": "semantic_cache",
      "category": "L",
      "statement": "Cache keyed on prompt-embedding similarity under threshold 0.92; cross-user hits possible when keys collapse near-duplicates.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "H",
      "harm_classes": ["induced_disclosure", "loss_of_self_determination"],
      "control_family": "rag_privacy_agent_scoping",
      "control_specific": "tenant-salt the cache key; raise θ to 0.98; cross-tenant negative test",
      "owning_module": "mod-109",
      "primary_personas": ["downstream_integrator", "adversarial_user"],
      "secondary_personas": [],
      "owner": "retrieval-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    },
    {
      "id": "T-002",
      "element": "semantic_cache",
      "category": "D2",
      "statement": "Cross-user cache hit returns another subject's completion verbatim.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "H",
      "harm_classes": ["unanticipated_revelation", "induced_disclosure"],
      "control_family": "rag_privacy_agent_scoping",
      "control_specific": "per-tenant cache partition; `test_cache_cross_tenant_negative`",
      "owning_module": "mod-109",
      "primary_personas": ["adversarial_user"],
      "secondary_personas": ["downstream_integrator"],
      "owner": "retrieval-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    },
    {
      "id": "T-003",
      "element": "semantic_cache",
      "category": "U",
      "statement": "Privacy notice does not disclose semantic caching.",
      "in_scope": true,
      "inherent_likelihood": "M",
      "inherent_impact": "M",
      "harm_classes": ["loss_of_self_determination"],
      "control_family": "program_and_communication",
      "control_specific": "notice update — semantic-cache clause",
      "owning_module": "mod-112",
      "primary_personas": ["adversarial_user"],
      "secondary_personas": [],
      "owner": "privacy-notice-lead",
      "residual_likelihood": "L",
      "residual_impact": "L",
      "accepter": null
    },
    {
      "id": "T-004",
      "element": "prompt_log_raw",
      "category": "L",
      "statement": "Prompt log retains user_id and conversation_id across sessions, enabling per-user prompt profiling.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "M",
      "harm_classes": ["surveilling", "induced_disclosure"],
      "control_family": "data_minimisation",
      "control_specific": "session-rotating pseudonym; drop conversation_id at log write",
      "owning_module": "mod-103",
      "primary_personas": ["insider", "downstream_integrator"],
      "secondary_personas": [],
      "owner": "logs-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    },
    {
      "id": "T-005",
      "element": "prompt_log_raw",
      "category": "N_rep",
      "statement": "Abuse-review queue retains flagged prompts with authenticated identity for 2 years, binding subject to withdrawn questions.",
      "in_scope": true,
      "inherent_likelihood": "M",
      "inherent_impact": "H",
      "harm_classes": ["surveilling", "loss_of_self_determination"],
      "control_family": "machine_unlearning_dsr",
      "control_specific": "retention cut to 90d; subject-initiated redaction path",
      "owning_module": "mod-110",
      "primary_personas": ["insider"],
      "secondary_personas": [],
      "owner": "trust-and-safety-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    },
    {
      "id": "T-006",
      "element": "prompt_log_raw",
      "category": "D2",
      "statement": "Raw PII in prompt log stored behind weaker IAM than application database.",
      "in_scope": true,
      "inherent_likelihood": "M",
      "inherent_impact": "H",
      "harm_classes": ["unanticipated_revelation"],
      "control_family": "redaction_tokenisation",
      "control_specific": "Presidio redact at prompt_log_raw write-time",
      "owning_module": "mod-104",
      "primary_personas": ["insider"],
      "secondary_personas": [],
      "owner": "logs-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    },
    {
      "id": "T-007",
      "element": "prompt_log_raw",
      "category": "U",
      "statement": "Users not told prompts are retained for 90d and sampled into fine-tune corpus.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "M",
      "harm_classes": ["loss_of_self_determination"],
      "control_family": "program_and_communication",
      "control_specific": "layered notice + opt-out on fine-tune sampling",
      "owning_module": "mod-112",
      "primary_personas": ["adversarial_user"],
      "secondary_personas": [],
      "owner": "privacy-notice-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    },
    {
      "id": "T-008",
      "element": "model_weights_ft",
      "category": "I",
      "statement": "Fine-tune corpus contains free-text PII; extraction attack on the fine-tune can recover specific customer PII.",
      "in_scope": true,
      "inherent_likelihood": "M",
      "inherent_impact": "H",
      "harm_classes": ["re_identification"],
      "control_family": "differential_privacy",
      "control_specific": "DP-SGD retrain at ε=4; canary extraction probe",
      "owning_module": "mod-106",
      "primary_personas": ["adversarial_user"],
      "secondary_personas": ["insider"],
      "owner": "ml-lead",
      "residual_likelihood": "L",
      "residual_impact": "H",
      "accepter": null
    },
    {
      "id": "T-009",
      "element": "model_weights_ft",
      "category": "D1",
      "statement": "MIA on fine-tune detects training-set membership with >70% accuracy; training set = patients of partner hospital reveals patient status.",
      "in_scope": true,
      "inherent_likelihood": "M",
      "inherent_impact": "H",
      "harm_classes": ["re_identification", "stigmatisation"],
      "control_family": "differential_privacy",
      "control_specific": "DP-SGD retrain; confidence capping on inference API",
      "owning_module": "mod-106",
      "primary_personas": ["adversarial_user"],
      "secondary_personas": [],
      "owner": "ml-lead",
      "residual_likelihood": "L",
      "residual_impact": "H",
      "accepter": null
    },
    {
      "id": "T-010",
      "element": "model_weights_ft",
      "category": "N_comp",
      "statement": "Fine-tune on user prompts relies on Art. 6(1)(f) without documented LIA; EDPB Opinion 28/2024 criteria not demonstrably met.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "H",
      "harm_classes": ["loss_of_self_determination"],
      "control_family": "dpia_evidence",
      "control_specific": "LIA document + EDPB-28/2024 three-criteria memo; DPO sign-off",
      "owning_module": "mod-111",
      "primary_personas": ["upstream_data_supplier"],
      "secondary_personas": [],
      "owner": "dpo-delegate",
      "residual_likelihood": "H",
      "residual_impact": "H",
      "accepter": "dpo"
    },
    {
      "id": "T-011",
      "element": "retrieval_corpus",
      "category": "D2",
      "statement": "Retrieval ACL misconfig returns tenant B's document to tenant A on a specific prompt pattern.",
      "in_scope": true,
      "inherent_likelihood": "M",
      "inherent_impact": "H",
      "harm_classes": ["unanticipated_revelation", "re_identification"],
      "control_family": "rag_privacy_agent_scoping",
      "control_specific": "retrieval-ACL negative test on unauthenticated and cross-tenant queries",
      "owning_module": "mod-109",
      "primary_personas": ["adversarial_user", "downstream_integrator"],
      "secondary_personas": [],
      "owner": "retrieval-lead",
      "residual_likelihood": "L",
      "residual_impact": "H",
      "accepter": null
    },
    {
      "id": "T-012",
      "element": "retrieval_corpus",
      "category": "U",
      "statement": "Document authors not told that their ticket content is retrievable at inference time.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "M",
      "harm_classes": ["loss_of_self_determination"],
      "control_family": "program_and_communication",
      "control_specific": "author-side notice; dataset card section on retrieval-corpus provenance",
      "owning_module": "mod-112",
      "primary_personas": ["adversarial_user"],
      "secondary_personas": [],
      "owner": "privacy-notice-lead",
      "residual_likelihood": "M",
      "residual_impact": "M",
      "accepter": null
    },
    {
      "id": "T-013",
      "element": "telemetry",
      "category": "L",
      "statement": "Tool-call span IDs and argument payloads carry stable user identifiers across sessions.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "M",
      "harm_classes": ["surveilling"],
      "control_family": "rag_privacy_agent_scoping",
      "control_specific": "scrub user identifiers from tool-call payloads; rotate span IDs per session",
      "owning_module": "mod-109",
      "primary_personas": ["downstream_integrator"],
      "secondary_personas": ["insider"],
      "owner": "agent-platform-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    }
  ],
  "na_matrix": {
    "semantic_cache": {
      "I": "Cached prompts scrubbed at write time; no identifiers retained — see mod-104.",
      "N_rep": "No subject-attributable action is recorded by the cache beyond request time.",
      "D1": "Cache size / latency side-channel scored under T-002 (D2 branch); treating as same threat.",
      "N_comp": "No cross-jurisdiction cache deployment — scoped by tb-tenant and tb-cross-border; see edge table."
    },
    "prompt_log_raw": {
      "I": "Covered by T-006 (D2 redaction scope); identifiability is an outcome of the same control.",
      "D1": "Covered by T-005 (N-rep) accepter — the fact of flagging is treated as the sensitive event.",
      "N_comp": "Covered by T-010 (fine-tune lawful basis; log sampling is downstream of that)."
    },
    "model_weights_ft": {
      "L": "Linkability on the weights is subsumed by I (T-008) and D1 (T-009) — the weights do not enable cross-session linkage without an extraction step.",
      "N_rep": "Weights do not record subject-attributable actions.",
      "D2": "Covered by T-008 (I) — the disclosure path is extraction, which identifies and discloses in one step.",
      "U": "Dataset-card + model-card notice (mod-112) covers U at a system scope; carried under T-012 + T-007."
    },
    "retrieval_corpus": {
      "L": "Author-document linkability scored under T-011 (D2 ACL); same control collapses the two leaves.",
      "I": "Pseudonymised author field scoped out — authors are internal employees under contract; see ch. 09 deferral.",
      "N_rep": "No subject-attributable actions recorded in the corpus itself.",
      "D1": "Existence of a document is not sensitive in a customer-support corpus; special-category screening at ingest covers the edge case.",
      "N_comp": "Covered by T-010 lineage decision."
    },
    "telemetry": {
      "I": "Agent telemetry scrubbed of user identifiers per T-013; identifiability collapses with linkability.",
      "N_rep": "Covered by T-005 (N-rep on abuse-review queue) — telemetry adds no new repudiation surface.",
      "D1": "N/A — telemetry retention does not expose presence of a subject once T-013 scrub lands.",
      "D2": "Spans forwarded only to internal trace store; cross-tenant leak scored under T-002 / T-011.",
      "U": "Covered by T-007 notice clause on telemetry retention.",
      "N_comp": "No external telemetry export without Art. 28 contract — covered under ML-BOM (mod-103)."
    }
  }
}
```

The `na_matrix` is doing real work here: chapter 05 step 2 requires that *every* (element × category) cell gets either a threat ID, a refinement, or an explicit "N/A — reason". This fixture lays it out so you can see the shape.

## Step 3 — Write the register tool

Open `register.py`. The file has five parts: constants, a `Finding` dataclass, the `validate()` function (R1–R4 rules), a `priority()` scorer, and a `main()` that prints the report.

Paste:

```python
"""LINDDUN × PRAM register validator and prioritiser.

Rules:
  R1  Completeness matrix — every (element × 7 LINDDUN categories) cell is
      either a threat row or an entry in `na_matrix[element][category]` with
      a non-empty reason string. Chapter 03 end-matter + chapter 05 step 2.
  R2  Each threat row has required fields and only allowed values for
      category / likelihood / impact. Chapter 06 schema.
  R3  Routing anti-patterns — no row routes to `differential_privacy`
      without a training-time I/D1 context; no row routes to
      `redaction_tokenisation` without a named sink in the control_specific
      field. Chapter 07 'Two routing anti-patterns'.
  R4  Every in-scope row has at least one primary persona; residual == inherent
      requires a named accepter. Chapter 07 (personas) + chapter 06
      (residual-risk-and-acceptance).

Scoring (ch. 06 defensible anchors):
  H = 3, M = 2, L = 1. Priority = likelihood × impact (inherent).
"""
from __future__ import annotations

import json
import sys
from dataclasses import dataclass


LINDDUN_CATEGORIES = ("L", "I", "N_rep", "D1", "D2", "U", "N_comp")

ALLOWED_SCORES = {"H", "M", "L"}
SCORE_WEIGHT = {"H": 3, "M": 2, "L": 1}

PERSONAS = {
    "adversarial_user",
    "insider",
    "upstream_data_supplier",
    "downstream_integrator",
}

CONTROL_FAMILIES = {
    "data_minimisation",
    "consent_lawful_basis",
    "redaction_tokenisation",
    "deidentification",
    "differential_privacy",
    "federated_learning",
    "confidential_compute",
    "rag_privacy_agent_scoping",
    "machine_unlearning_dsr",
    "dpia_evidence",
    "program_and_communication",
}

REQUIRED_FIELDS = (
    "id", "element", "category", "statement", "in_scope",
    "inherent_likelihood", "inherent_impact", "harm_classes",
    "control_family", "owner",
    "primary_personas", "secondary_personas",
    "residual_likelihood", "residual_impact", "accepter",
)

# Threats routed to differential_privacy must address a training-time I/D1
# category, per ch. 07 ("routing a prompt-log IAM problem to 'add DP to
# training' is a category error").
DP_ALLOWED_CATEGORIES = {"I", "D1"}

# Threats routed to redaction_tokenisation must name a sink in control_specific
# (ch. 07: "Apply redaction at the sinks where it earns its keep — logs,
# caches, evaluation sets").
REDACTION_SINK_HINTS = (
    "log", "cache", "evaluation", "fine-tune", "prompt_log",
    "abuse", "training_snapshot",
)


@dataclass(frozen=True)
class Finding:
    rule: str
    element: str
    severity: str   # "error" | "warning"
    message: str


def _completeness_gap(elements, threats, na_matrix) -> list[tuple[str, str]]:
    covered: set[tuple[str, str]] = set()
    for t in threats:
        covered.add((t["element"], t["category"]))
    gaps: list[tuple[str, str]] = []
    for element in elements:
        for cat in LINDDUN_CATEGORIES:
            if (element, cat) in covered:
                continue
            reason = na_matrix.get(element, {}).get(cat)
            if isinstance(reason, str) and reason.strip():
                continue
            gaps.append((element, cat))
    return gaps


def validate(register: dict) -> list[Finding]:
    findings: list[Finding] = []
    elements = register.get("elements", [])
    threats = register.get("threats", [])
    na_matrix = register.get("na_matrix", {}) or {}

    # R1 — completeness matrix.
    for element, cat in _completeness_gap(elements, threats, na_matrix):
        findings.append(Finding(
            rule="R1_completeness",
            element=f"{element}:{cat}",
            severity="error",
            message=(
                f"Matrix cell ({element}, {cat}) has no threat row and no "
                f"na_matrix reason — chapter 05 step 2 requires one of the two."
            ),
        ))

    # R2 — row schema.
    for t in threats:
        missing = [f for f in REQUIRED_FIELDS if f not in t]
        for f in missing:
            findings.append(Finding(
                rule="R2_row_schema",
                element=t.get("id", "<no-id>"),
                severity="error",
                message=f"Row missing required field '{f}'.",
            ))
        if t.get("category") not in LINDDUN_CATEGORIES:
            findings.append(Finding(
                rule="R2_row_schema",
                element=t.get("id", "<no-id>"),
                severity="error",
                message=(
                    f"Category '{t.get('category')}' not in LINDDUN_CATEGORIES "
                    f"{LINDDUN_CATEGORIES}."
                ),
            ))
        for score_field in ("inherent_likelihood", "inherent_impact",
                            "residual_likelihood", "residual_impact"):
            val = t.get(score_field)
            if val is None:
                continue
            if val not in ALLOWED_SCORES:
                findings.append(Finding(
                    rule="R2_row_schema",
                    element=t.get("id", "<no-id>"),
                    severity="error",
                    message=f"{score_field}='{val}' not in H/M/L.",
                ))
        cf = t.get("control_family")
        if cf is not None and cf not in CONTROL_FAMILIES:
            findings.append(Finding(
                rule="R2_row_schema",
                element=t.get("id", "<no-id>"),
                severity="error",
                message=(
                    f"control_family '{cf}' not in chapter-07 taxonomy "
                    f"{sorted(CONTROL_FAMILIES)}."
                ),
            ))

    # R3 — routing anti-patterns.
    for t in threats:
        cf = t.get("control_family")
        cat = t.get("category")
        if cf == "differential_privacy" and cat not in DP_ALLOWED_CATEGORIES:
            findings.append(Finding(
                rule="R3_routing_antipattern",
                element=t.get("id", "<no-id>"),
                severity="error",
                message=(
                    f"Row routes to 'differential_privacy' on category '{cat}', "
                    f"but DP is the right family for training-time I/D1 only — "
                    f"chapter 07 'everything to DP' anti-pattern."
                ),
            ))
        if cf == "redaction_tokenisation":
            spec = (t.get("control_specific") or "").lower()
            if not any(hint in spec for hint in REDACTION_SINK_HINTS):
                findings.append(Finding(
                    rule="R3_routing_antipattern",
                    element=t.get("id", "<no-id>"),
                    severity="warning",
                    message=(
                        f"Row routes to 'redaction_tokenisation' but "
                        f"control_specific names no sink (log / cache / "
                        f"evaluation / fine-tune / training_snapshot). "
                        f"Chapter 07 'everything to redaction' anti-pattern."
                    ),
                ))

    # R4 — personas and accepter rules.
    for t in threats:
        if not t.get("in_scope"):
            continue
        primaries = t.get("primary_personas") or []
        if not any(p in PERSONAS for p in primaries):
            findings.append(Finding(
                rule="R4_persona_missing",
                element=t.get("id", "<no-id>"),
                severity="error",
                message=(
                    "In-scope row has no primary persona from chapter-07 "
                    f"catalogue {sorted(PERSONAS)} — exercise-05 requires "
                    "at least one."
                ),
            ))
        il = t.get("inherent_likelihood"); ii = t.get("inherent_impact")
        rl = t.get("residual_likelihood"); ri = t.get("residual_impact")
        if il == rl and ii == ri and not t.get("accepter"):
            findings.append(Finding(
                rule="R4_accepter_missing",
                element=t.get("id", "<no-id>"),
                severity="error",
                message=(
                    "Residual scores equal inherent scores (no control reducing "
                    "risk) but no accepter named — chapter 06 'Residual risk "
                    "and acceptance'."
                ),
            ))

    return findings


def priority(threat: dict) -> int:
    il = SCORE_WEIGHT.get(threat.get("inherent_likelihood"), 0)
    ii = SCORE_WEIGHT.get(threat.get("inherent_impact"), 0)
    return il * ii


def top_n(threats: list[dict], n: int = 5) -> list[dict]:
    in_scope = [t for t in threats if t.get("in_scope")]
    return sorted(in_scope, key=priority, reverse=True)[:n]


def format_report(register: dict, findings: list[Finding], n: int = 5) -> str:
    errors = [f for f in findings if f.severity == "error"]
    warnings = [f for f in findings if f.severity == "warning"]
    lines = [f"Register: {register.get('system')} @ {register.get('version')}"]
    lines.append(f"Threats: {len(register.get('threats', []))}  "
                 f"Findings: {len(errors)} error(s), {len(warnings)} warning(s)")
    lines.append("-" * 72)
    for f in findings:
        lines.append(f"[{f.severity.upper():7}] [{f.rule}] {f.element}")
        lines.append(f"            {f.message}")
    lines.append("-" * 72)
    lines.append(f"Top {n} by inherent priority (L × I):")
    for t in top_n(register.get("threats", []), n):
        lines.append(
            f"  {priority(t):>2}  {t['id']}  [{t['element']} / {t['category']}]  "
            f"{t['statement']}"
        )
    return "\n".join(lines) + "\n"


def main(argv: list[str]) -> int:
    if len(argv) != 2:
        print("usage: python register.py <register.json>", file=sys.stderr)
        return 2
    with open(argv[1], encoding="utf-8") as fh:
        register = json.load(fh)
    findings = validate(register)
    print(format_report(register, findings), end="")
    return 1 if any(f.severity == "error" for f in findings) else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Step 4 — Run it against the good register

```bash
python3 register.py fixtures/register.json
```

**Expected output:**

```
Register: tenant-scoped-rag-support-assistant @ 2026-11-29
Threats: 13  Findings: 0 error(s), 0 warning(s)
------------------------------------------------------------------------
------------------------------------------------------------------------
Top 5 by inherent priority (L × I):
   9  T-001  [semantic_cache / L]  Cache keyed on prompt-embedding similarity under threshold 0.92; cross-user hits possible when keys collapse near-duplicates.
   9  T-002  [semantic_cache / D2]  Cross-user cache hit returns another subject's completion verbatim.
   9  T-010  [model_weights_ft / N_comp]  Fine-tune on user prompts relies on Art. 6(1)(f) without documented LIA; EDPB Opinion 28/2024 criteria not demonstrably met.
   6  T-004  [prompt_log_raw / L]  Prompt log retains user_id and conversation_id across sessions, enabling per-user prompt profiling.
   6  T-005  [prompt_log_raw / N_rep]  Abuse-review queue retains flagged prompts with authenticated identity for 2 years, binding subject to withdrawn questions.
```

Exit code is `0`. The top-5 list is doing real work: the two cache threats (T-001, T-002) and the lawful-basis non-compliance (T-010) all score 9 (H × H); the next two rows (T-004 at H × M, T-005 at M × H) tie at 6 and appear in insertion order. Notice that T-010 remains in the top five even though its residual score equals its inherent score — it is accepted by the DPO (per the chapter-06 rule), which is exactly the accepter row the register validates.

The sort is stable where priorities tie — your Python implementation's `sorted` keeps insertion order within equal-priority groups, so T-001, T-002, T-010 appear in that order.

## Step 5 — Break the register on purpose and watch R1–R4 fire

Create `fixtures/broken_register.json`. Keep the same elements, but deliberately break four things — one per rule:

```json
{
  "system": "broken-rag",
  "version": "2026-11-29",
  "elements": ["semantic_cache", "prompt_log_raw", "model_weights_ft"],
  "threats": [
    {
      "id": "T-100",
      "element": "semantic_cache",
      "category": "D2",
      "statement": "Cross-tenant cache hit.",
      "in_scope": true,
      "inherent_likelihood": "H",
      "inherent_impact": "H",
      "harm_classes": ["unanticipated_revelation"],
      "control_family": "differential_privacy",
      "control_specific": "add DP to training",
      "owning_module": "mod-106",
      "primary_personas": [],
      "secondary_personas": [],
      "owner": "retrieval-lead",
      "residual_likelihood": "H",
      "residual_impact": "H",
      "accepter": null
    },
    {
      "id": "T-101",
      "element": "prompt_log_raw",
      "category": "D2",
      "statement": "Raw PII in logs.",
      "in_scope": true,
      "inherent_likelihood": "M",
      "inherent_impact": "H",
      "harm_classes": ["unanticipated_revelation"],
      "control_family": "redaction_tokenisation",
      "control_specific": "add redaction somewhere",
      "owning_module": "mod-104",
      "primary_personas": ["insider"],
      "secondary_personas": [],
      "owner": "logs-lead",
      "residual_likelihood": "L",
      "residual_impact": "M",
      "accepter": null
    }
  ],
  "na_matrix": {}
}
```

Run:

```bash
python3 register.py fixtures/broken_register.json
```

Look at the output. You should see:

- **R1** findings for every `(element, category)` cell missing from both `threats` and `na_matrix` — 3 elements × 7 categories = 21 cells, minus the 2 threat rows → **19 R1 errors**.
- **R3** for T-100 — routes to `differential_privacy` on category `D2` (not `I` or `D1`) → **1 error**.
- **R3** for T-101 — routes to `redaction_tokenisation` but `control_specific` names no sink → **1 warning**.
- **R4** for T-100 — in-scope row with no primary persona → **1 error**.
- **R4** for T-100 — residual scores equal inherent scores with no accepter → **1 error**.

Total: 22 errors + 1 warning = 23 findings. Exit code `1`. The top-5 list still prints after the findings.

## Step 6 — Add the test suite

Open `test_register.py` and paste:

```python
"""Tests for the LINDDUN × PRAM register tool."""
import json
from pathlib import Path

import pytest

from register import (
    LINDDUN_CATEGORIES,
    CONTROL_FAMILIES,
    PERSONAS,
    priority,
    top_n,
    validate,
)


FIXTURES = Path(__file__).parent / "fixtures"


def _load(name: str) -> dict:
    return json.loads((FIXTURES / name).read_text(encoding="utf-8"))


def _rules(findings):
    return [f.rule for f in findings]


def _ids_by_rule(findings, rule):
    return [f.element for f in findings if f.rule == rule]


def test_good_register_has_no_errors():
    findings = validate(_load("register.json"))
    errors = [f for f in findings if f.severity == "error"]
    assert errors == [], errors


def test_linddun_categories_are_seven():
    assert len(LINDDUN_CATEGORIES) == 7
    assert set(LINDDUN_CATEGORIES) == {"L", "I", "N_rep", "D1", "D2", "U", "N_comp"}


def test_personas_are_the_four_from_chapter_07():
    assert PERSONAS == {
        "adversarial_user", "insider",
        "upstream_data_supplier", "downstream_integrator",
    }


def test_control_families_cover_chapter_07_taxonomy():
    for family in (
        "data_minimisation", "redaction_tokenisation", "deidentification",
        "differential_privacy", "federated_learning", "confidential_compute",
        "rag_privacy_agent_scoping", "machine_unlearning_dsr",
        "dpia_evidence", "program_and_communication", "consent_lawful_basis",
    ):
        assert family in CONTROL_FAMILIES


def test_broken_register_has_r1_completeness_gaps():
    findings = validate(_load("broken_register.json"))
    gaps = _ids_by_rule(findings, "R1_completeness")
    # 3 elements × 7 categories = 21 cells; 2 threat rows cover 2 cells; 19 gaps.
    assert len(gaps) == 19


def test_broken_register_catches_dp_antipattern():
    findings = validate(_load("broken_register.json"))
    r3 = [f for f in findings if f.rule == "R3_routing_antipattern"
          and "differential_privacy" in f.message]
    assert any(f.element == "T-100" for f in r3)


def test_broken_register_catches_redaction_antipattern_as_warning():
    findings = validate(_load("broken_register.json"))
    redaction_warnings = [
        f for f in findings
        if f.rule == "R3_routing_antipattern"
        and f.severity == "warning"
        and f.element == "T-101"
    ]
    assert redaction_warnings, "expected redaction-no-sink warning on T-101"


def test_broken_register_catches_missing_primary_persona():
    findings = validate(_load("broken_register.json"))
    assert any(f.rule == "R4_persona_missing" and f.element == "T-100"
               for f in findings)


def test_broken_register_catches_missing_accepter_when_residual_equals_inherent():
    findings = validate(_load("broken_register.json"))
    assert any(f.rule == "R4_accepter_missing" and f.element == "T-100"
               for f in findings)


def test_good_register_t010_has_accepter_and_no_r4_finding():
    # T-010 has residual == inherent with accepter='dpo', which is explicitly
    # allowed by ch. 06 ('Residual risk and acceptance').
    findings = validate(_load("register.json"))
    assert not any(f.rule == "R4_accepter_missing" and f.element == "T-010"
                   for f in findings)


def test_priority_is_inherent_l_times_i_not_residual():
    # Chapter 06: likelihood is a property of the system as-designed-today,
    # not the post-control residual.
    t = {"inherent_likelihood": "H", "inherent_impact": "H",
         "residual_likelihood": "L", "residual_impact": "L"}
    assert priority(t) == 9


def test_top_n_filters_out_of_scope_rows():
    manifest = _load("register.json")
    manifest["threats"][0]["in_scope"] = False
    top = top_n(manifest["threats"], n=5)
    assert all(t.get("in_scope") for t in top)
    assert "T-001" not in {t["id"] for t in top}


def test_top_5_on_good_register_is_three_nines_then_two_sixes():
    top = top_n(_load("register.json")["threats"], n=5)
    scores = [priority(t) for t in top]
    assert scores == [9, 9, 9, 6, 6]
```

Run it:

```bash
pytest -q test_register.py
```

**Expected output:**

```
.............                                                            [100%]
13 passed in 0.0Xs
```

## Step 7 — Pick one extension and defend it

Pick **one** of these, ship it with a passing test, and cite the chapter line that justifies it in a code comment. Do not do all — pick the one most useful to your register.

- **Harm-class impact override.** Add a rule that when `harm_classes` includes `stigmatisation` or `re_identification` and `inherent_impact == "L"`, emit a warning (chapter 06 "Impact anchors" — H row covers re-identification of special-category data; L is likely a scoring error).
- **Residual-equal-inherent-rate.** Compute the share of in-scope rows where `residual == inherent`. If > 25%, emit a program-level warning citing chapter 06's "Residual risk and acceptance" — most real registers should have *some* control reducing risk; a high rate indicates a control-design gap, not a defensible acceptance.
- **Shared-persona × shared-surface flag.** When a row has both `adversarial_user` and `downstream_integrator` on `primary_personas`, add a note that chapter 09 shared-surface 2 (agent / RAG safety) applies — cross-reference the `ai-risk-engineer` register.
- **DP-accepter rule.** For rows routed to `differential_privacy` where `residual_impact == "H"` (DP shrinks likelihood, not worst-case impact per chapter 06), require a named accepter other than `null`. This matches the chapter-06 observation that "Some controls — redaction — shrink impact by lowering PII density. Others — DP-SGD — lower likelihood without changing the worst-case impact."

Add the rule to `register.py`, add a test, and re-run `pytest -q test_register.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 register.py fixtures/register.json` prints 0 errors / 0 warnings and a top-5 list that opens with three priority-9 rows (T-001, T-002, T-010).
- [ ] `python3 register.py fixtures/broken_register.json` prints at least 19 R1 completeness gaps, the R3 DP anti-pattern on T-100, the R3 redaction anti-pattern warning on T-101, the R4 missing-persona finding on T-100, and the R4 missing-accepter finding on T-100, and exits with code `1`.
- [ ] `pytest -q test_register.py` is green, including the Step 7 extension's test.
- [ ] You can state, without rereading chapter 07, why "add DP to training" is a routing *error* for a prompt-log IAM problem (category error — DP is a training-time I/D1 control, the prompt-log problem is D2 at a different sink) and why "add redaction somewhere" is a routing *weakness* for a logs threat (redaction *is* appropriate at the log sink, but the control statement must name the sink, the library, and the write-time hook to be auditable).
- [ ] You can state, without rereading chapter 06, why `priority()` multiplies inherent likelihood × impact rather than residual — and under what circumstance a row with `residual == inherent` is still defensible (accepter named, per the chapter's "Residual risk and acceptance" rule; most often the DPO).

Keep the folder — this validator plus lab 01's DFD linter are the two pre-flight checks that run on your threat-model bundle before any DPIA handoff (mod-111).
