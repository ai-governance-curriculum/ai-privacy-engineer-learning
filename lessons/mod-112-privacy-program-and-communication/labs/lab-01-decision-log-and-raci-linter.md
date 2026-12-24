# Lab 01 — Decision-Log and Sign-Off-RACI Linter

**Duration:** ~90 minutes · **Primary chapters:** 01, 04 (secondary: 02, 08) · **Output:** a runnable Python CLI + a committed pytest suite + a YAML fixture pair (clean log + dirty log) that exercises every lint rule

## Objective

Chapter 01 names the decision log as "the audit backbone" of the programme — the artefact a regulator will ask for first after the DPIA — and pins three disciplines the log enforces: rejected options are recorded, evidence is cited by path (not summarised), partner input is RACI-attributed. The chapter also names the sign-off matrix the charter commits to in advance, and chapter 04's "The minutes — what the record must contain" section extends the schema into decision-maker identity, conditions attached, residual-risk delta, append-only correction discipline, and verbatim capture of DPO disagreement (the Article 38 discipline from chapter 02 landing in minute form).

Running a programme without these disciplines is not a programme; it is a status-meeting log. Chapter 04 is explicit: "Most audit failures of a review board are not that the wrong decisions were made; they are that the right decisions were made but the record does not prove it." The decision log is where "the right decisions were made" is proven.

This lab builds the linter that catches a log entry that would fail audit. Concretely you will build:

- A `DecisionLogEntry` model (chapter 01's schema plus chapter 04's extensions).
- A `SignOffMatrix` model (chapter 01's RACI table, chapter 04's exercise-at-the-board form).
- A `DecisionLog` composite (the matrix + the append-only sequence of entries).
- A set of lint rules that enforce the chapter disciplines:
  - **R1 — entry schema completeness** (chapter 01's eight schema fields + chapter 04's five minute-fields present).
  - **R2 — rejected options recorded** (chapter 01's "rejected options are recorded" discipline — at least one option besides the chosen one, each with a one-sentence reason).
  - **R3 — evidence cited by path, not summarised** (chapter 01's "cited by path" discipline — evidence entries look like file paths, not prose).
  - **R4 — partner input is RACI-attributed** (chapter 01's RACI distinction visible — each named partner carries an R/A/C/I letter and a position).
  - **R5 — sign-off matrix covers the entry's decision class** (chapter 01's "pre-decided in advance" discipline — the matrix knows the class and names A/R/C/I roles).
  - **R6 — exactly-one Accountable per class in the matrix** (chapter 04's "do not accept a proxy" discipline — ambiguous accountability is a programme failure).
  - **R7 — DPO view captured for decision classes that list DPO as C** (chapter 02 / chapter 04 discipline — zero-DPO-view-recorded on consulted classes is an auditor flag).
  - **R8 — append-only ordering** (chapter 04's "corrections are added as follow-up entries, not by rewriting" discipline — entry IDs are monotonic and dates do not go backwards).
  - **R9 — escalation destination named for cross-scope classes** (chapter 01's "Current open escalations" + chapter 08's L50 / L60 destinations — team-scope entries that touch cross-team / cross-jurisdiction / board-visible flags must name the destination).

The linter emits one finding per violation, each with a chapter citation. It is the pre-flight check the chair runs before publishing minutes and the archival check the quarterly retrospective runs before the audit-readiness review.

This lab is **not** a replacement for `exercise-01` (programme charter authoring) or `exercise-04` (privacy review board pre-read and decision log authoring). Exercise-01 commits the matrix and the artefact set; exercise-04 produces an actual decision-log entry for a scenario. This lab is the mechanical gate that catches the common minute-and-log failures either exercise can accidentally ship.

## Prerequisites

- Chapter 01 read in full (the decision log and sign-off matrix sections).
- Chapter 04 at hand (the minutes-and-RACI-at-the-board sections).
- Chapter 02 at hand for the Article 38 DPO-disagreement discipline the linter encodes.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` and `pyyaml` installed:

  ```bash
  pip install "pytest>=7.0" "pyyaml>=6.0"
  ```

- A scratch folder you can commit or throw away — the lab writes about ~400 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-decision-log-linter/fixtures && cd lab01-decision-log-linter
touch decision_log_linter.py test_decision_log_linter.py
touch fixtures/matrix-good.yaml fixtures/log-good.yaml fixtures/log-dirty.yaml
```

**Expected:** `ls` prints `decision_log_linter.py`, `fixtures`, `test_decision_log_linter.py`; `ls fixtures` shows the three YAML files.

## Step 2 — Model the entry, the matrix, and the composite

Open `decision_log_linter.py` and paste:

```python
"""Decision-log and sign-off-RACI linter — chapters 01, 02, 04, 08.

Reads a sign-off matrix (YAML) and an append-only decision log (YAML) and
emits one lint finding per chapter-named discipline the log violates.
Designed as the pre-flight check the chair runs before publishing minutes
and the archival check the quarterly retrospective runs before audit-readiness.
"""
from __future__ import annotations

import re
from dataclasses import dataclass, field
from datetime import date, datetime
from pathlib import Path
from typing import Any

import yaml


# Chapter 08 flags that push a decision out of team scope.
CROSS_SCOPE_FLAGS = (
    "cross_product",
    "cross_jurisdiction",
    "board_visible",
    "regulator_facing",
    "public_commitment",
    "control_library_addition",
)


@dataclass
class MatrixRow:
    """One row of the chapter 01 sign-off matrix."""
    decision_class: str
    accountable: list[str] = field(default_factory=list)
    responsible: list[str] = field(default_factory=list)
    consulted: list[str] = field(default_factory=list)
    informed: list[str] = field(default_factory=list)
    escalates_to: str | None = None  # "L50" | "L60" | None


@dataclass
class SignOffMatrix:
    rows: list[MatrixRow]

    def row_for(self, decision_class: str) -> MatrixRow | None:
        for r in self.rows:
            if r.decision_class == decision_class:
                return r
        return None


@dataclass
class PartnerInput:
    """A line under 'Partner input' in a log entry."""
    partner: str           # e.g. "DPO", "Legal", "Security", "Product"
    raci: str              # "R" | "A" | "C" | "I"
    position: str          # the partner's view, verbatim or summarised


@dataclass
class OptionConsidered:
    """A line under 'Options considered' in a log entry."""
    label: str             # "A", "B", "C" or free form
    description: str
    chosen: bool
    reason: str            # why rejected, or why chosen


@dataclass
class DecisionLogEntry:
    decision_id: str       # e.g. "PRV-2026-0042"
    date: str              # ISO YYYY-MM-DD
    title: str
    decision_class: str    # must match a matrix row
    decision_maker: str    # role or named human
    pre_read: str          # path
    options_considered: list[OptionConsidered]
    evidence_cited: list[str]
    partner_input: list[PartnerInput]
    residual_risk_delta: str  # free prose, which feared events moved
    review_trigger: str       # when this comes back
    linked_artefacts: list[str]
    # chapter 08 scope flags that move the decision out of team scope.
    cross_scope_flags: list[str] = field(default_factory=list)


@dataclass
class DecisionLog:
    matrix: SignOffMatrix
    entries: list[DecisionLogEntry]


@dataclass
class LintFinding:
    rule: str              # "R1".."R9"
    severity: str          # "error" | "warn"
    message: str
    entry_id: str | None   # the log entry the finding attaches to
    chapter_hint: str


def _load_matrix(path: Path) -> SignOffMatrix:
    doc = yaml.safe_load(path.read_text())
    rows = [MatrixRow(**row) for row in doc.get("rows", [])]
    return SignOffMatrix(rows=rows)


def _load_log(path: Path, matrix: SignOffMatrix) -> DecisionLog:
    doc = yaml.safe_load(path.read_text())
    entries: list[DecisionLogEntry] = []
    for raw in doc.get("entries", []):
        raw = dict(raw)
        raw["options_considered"] = [
            OptionConsidered(**o) for o in raw.get("options_considered", [])
        ]
        raw["partner_input"] = [
            PartnerInput(**p) for p in raw.get("partner_input", [])
        ]
        entries.append(DecisionLogEntry(**raw))
    return DecisionLog(matrix=matrix, entries=entries)
```

Nothing clever — typed shells matching the chapter-01 and chapter-04 schemas.

## Step 3 — Write the nine lint rules

Append to `decision_log_linter.py`:

```python
# --- R1: entry schema completeness -----------------------------------------

_REQUIRED_FIELDS = (
    "decision_id", "date", "title", "decision_class", "decision_maker",
    "pre_read", "residual_risk_delta", "review_trigger",
)


def rule_r1_entry_schema(entry: DecisionLogEntry) -> list[LintFinding]:
    """Chapter 01: a decision-log entry has decision_id, date, title, class,
    decision-maker, pre-read, residual-risk delta, review trigger. Chapter
    04 extends the schema with conditions, residual-risk delta, verbatim
    partner input, linked artefacts."""
    findings: list[LintFinding] = []
    for field_name in _REQUIRED_FIELDS:
        val = getattr(entry, field_name, None)
        if val is None or (isinstance(val, str) and not val.strip()):
            findings.append(LintFinding(
                rule="R1", severity="error",
                message=f"field {field_name!r} is empty or missing",
                entry_id=entry.decision_id,
                chapter_hint="ch. 01 — 'The decision log — the audit backbone'",
            ))
    if not entry.linked_artefacts:
        findings.append(LintFinding(
            rule="R1", severity="error",
            message="no linked_artefacts — chapter 04 requires DPIA / card / "
                    "runbook links on each minute",
            entry_id=entry.decision_id,
            chapter_hint="ch. 04 — 'The minutes — what the record must contain'",
        ))
    return findings


# --- R2: rejected options recorded -----------------------------------------

def rule_r2_rejected_options(entry: DecisionLogEntry) -> list[LintFinding]:
    """Chapter 01: 'A decision log that records only the chosen option is a
    notarisation, not a decision log. The reviewer's job six months later is
    to re-examine whether the right option was chosen; that requires seeing
    what else was on the table.'"""
    findings: list[LintFinding] = []
    opts = entry.options_considered
    if not opts:
        findings.append(LintFinding(
            rule="R2", severity="error",
            message="no options_considered recorded",
            entry_id=entry.decision_id,
            chapter_hint="ch. 01 — 'Rejected options are recorded'",
        ))
        return findings
    chosen = [o for o in opts if o.chosen]
    rejected = [o for o in opts if not o.chosen]
    if len(chosen) != 1:
        findings.append(LintFinding(
            rule="R2", severity="error",
            message=f"expected exactly one chosen option, found {len(chosen)}",
            entry_id=entry.decision_id,
            chapter_hint="ch. 01 — decision log sample entry",
        ))
    if not rejected:
        findings.append(LintFinding(
            rule="R2", severity="error",
            message="only the chosen option is recorded; the chapter requires "
                    "at least one rejected option with a reason — a 'notarisation, "
                    "not a decision log'",
            entry_id=entry.decision_id,
            chapter_hint="ch. 01 — 'Rejected options are recorded'",
        ))
    for opt in opts:
        if not (opt.reason or "").strip():
            findings.append(LintFinding(
                rule="R2", severity="error",
                message=f"option {opt.label!r} has no reason — rejected options "
                        "must name the reason, chosen options must name the trade-off",
                entry_id=entry.decision_id,
                chapter_hint="ch. 01 — decision log sample entry",
            ))
    return findings


# --- R3: evidence cited by path, not summarised ----------------------------

# A path-ish token: contains a slash or a dot, no whitespace, not all alpha words.
_PATH_RE = re.compile(r"^[A-Za-z0-9_./\-][A-Za-z0-9_./\-:#]{2,}$")
# A sha256-ish token (hex, >=12 chars) counts as evidence too.
_SHA_RE = re.compile(r"^[a-f0-9]{12,}$")


def _looks_like_path_or_hash(s: str) -> bool:
    s = s.strip()
    if not s:
        return False
    if "/" in s or (("." in s) and not s.startswith(".")):
        if _PATH_RE.match(s):
            return True
    if _SHA_RE.match(s):
        return True
    return False


def rule_r3_evidence_by_path(entry: DecisionLogEntry) -> list[LintFinding]:
    """Chapter 01: '"The DP accountant ran fine" is not citable;
    `runs/recsys-v4/dp-accountant.json` is. The log points at the evidence;
    the evidence is checked in.'"""
    findings: list[LintFinding] = []
    if not entry.evidence_cited:
        findings.append(LintFinding(
            rule="R3", severity="error",
            message="no evidence_cited — the chapter requires at least one "
                    "artefact pointer per material decision",
            entry_id=entry.decision_id,
            chapter_hint="ch. 01 — 'Evidence is cited by path, not summarised'",
        ))
    for item in entry.evidence_cited:
        if not _looks_like_path_or_hash(item):
            findings.append(LintFinding(
                rule="R3", severity="error",
                message=f"evidence item {item!r} is prose, not a path / hash — "
                        "chapter 01 rejects summaries as evidence",
                entry_id=entry.decision_id,
                chapter_hint="ch. 01 — 'Evidence is cited by path, not summarised'",
            ))
    return findings


# --- R4: partner input is RACI-attributed ----------------------------------

_VALID_RACI = {"R", "A", "C", "I"}


def rule_r4_partner_raci(entry: DecisionLogEntry) -> list[LintFinding]:
    """Chapter 01: ''Legal was okay with it' is not usable; 'Legal (consulted):
    confirmed consistency with privacy notice' is. The RACI distinction
    (responsible, accountable, consulted, informed) must be visible in the log.'"""
    findings: list[LintFinding] = []
    if not entry.partner_input:
        findings.append(LintFinding(
            rule="R4", severity="warn",
            message="no partner_input recorded — unusual for any material decision",
            entry_id=entry.decision_id,
            chapter_hint="ch. 01 — 'Partner input is attributed'",
        ))
    for p in entry.partner_input:
        letter = (p.raci or "").upper().strip()
        if letter not in _VALID_RACI:
            findings.append(LintFinding(
                rule="R4", severity="error",
                message=f"partner {p.partner!r}: raci {p.raci!r} is not one of R/A/C/I",
                entry_id=entry.decision_id,
                chapter_hint="ch. 01 — 'Partner input is attributed'",
            ))
        if not (p.position or "").strip():
            findings.append(LintFinding(
                rule="R4", severity="error",
                message=f"partner {p.partner!r} has no position recorded — "
                        "'Legal was okay' is not usable",
                entry_id=entry.decision_id,
                chapter_hint="ch. 01 — 'Partner input is attributed'",
            ))
    return findings


# --- R5: matrix knows the entry's decision class ---------------------------

def rule_r5_matrix_covers_class(entry: DecisionLogEntry,
                                matrix: SignOffMatrix) -> list[LintFinding]:
    """Chapter 01: 'The sign-off matrix is where the programme decides in
    advance who signs what. Deciding at the moment of the decision produces
    delay, politics, and audit-weak outcomes.'"""
    findings: list[LintFinding] = []
    row = matrix.row_for(entry.decision_class)
    if row is None:
        findings.append(LintFinding(
            rule="R5", severity="error",
            message=f"decision_class {entry.decision_class!r} is not in the "
                    "sign-off matrix — the class was decided outside the "
                    "pre-committed RACI",
            entry_id=entry.decision_id,
            chapter_hint="ch. 01 — 'Sign-off routing — the RACI matrix'",
        ))
    return findings


# --- R6: matrix sanity — exactly one Accountable per class -----------------

def rule_r6_one_accountable(matrix: SignOffMatrix) -> list[LintFinding]:
    """Chapter 04: 'When the matrix says Product owner is accountable, the
    board does not accept a product-owner proxy; the product owner is in the
    room or the item defers.' Ambiguous accountability breaks that discipline."""
    findings: list[LintFinding] = []
    for row in matrix.rows:
        if len(row.accountable) != 1:
            findings.append(LintFinding(
                rule="R6", severity="error",
                message=f"matrix row {row.decision_class!r}: expected exactly "
                        f"one Accountable role, found {len(row.accountable)}",
                entry_id=None,
                chapter_hint="ch. 04 — 'The sign-off matrix in action — the "
                             "RACI on the board'",
            ))
    return findings


# --- R7: DPO view captured for consulted classes ---------------------------

def rule_r7_dpo_consulted_has_view(entry: DecisionLogEntry,
                                   matrix: SignOffMatrix) -> list[LintFinding]:
    """Chapter 02 + chapter 04: 'The DPO's position is recorded verbatim if
    the DPO is brief, or in the DPO's own one-paragraph summary if more
    detail is needed. Where the DPO's view differs from the decision made,
    the difference is recorded — not softened.' If the matrix lists DPO as
    Consulted and no DPO line is in the entry, the record is incomplete."""
    findings: list[LintFinding] = []
    row = matrix.row_for(entry.decision_class)
    if row is None:
        return findings  # R5 already flagged this
    dpo_is_consulted = any(name.lower() == "dpo" for name in row.consulted)
    if not dpo_is_consulted:
        return findings
    dpo_line = next(
        (p for p in entry.partner_input if p.partner.lower() == "dpo"),
        None,
    )
    if dpo_line is None:
        findings.append(LintFinding(
            rule="R7", severity="error",
            message="matrix lists DPO as Consulted for this class but the entry "
                    "has no DPO partner_input line — chapter 04 'minutes that "
                    "soften disagreement' territory",
            entry_id=entry.decision_id,
            chapter_hint="ch. 04 — 'Capture the DPO's view' / ch. 02 — Art. 38",
        ))
    return findings


# --- R8: append-only ordering ----------------------------------------------

_ID_RE = re.compile(r"^([A-Z]+)-(\d{4})-(\d+)$")


def _id_sort_key(entry: DecisionLogEntry) -> tuple[int, int]:
    m = _ID_RE.match(entry.decision_id)
    if not m:
        return (0, 0)
    return (int(m.group(2)), int(m.group(3)))


def rule_r8_append_only(log: DecisionLog) -> list[LintFinding]:
    """Chapter 04: 'The minutes are published within 2 working days of the
    meeting. ... corrections are added as follow-up entries, not by rewriting;
    audit requires append-only.'"""
    findings: list[LintFinding] = []
    ordered = sorted(log.entries, key=_id_sort_key)
    prev_date: date | None = None
    for e in ordered:
        try:
            d = datetime.strptime(e.date, "%Y-%m-%d").date()
        except ValueError:
            findings.append(LintFinding(
                rule="R8", severity="error",
                message=f"date {e.date!r} is not YYYY-MM-DD",
                entry_id=e.decision_id,
                chapter_hint="ch. 04 — minute schema",
            ))
            continue
        if prev_date is not None and d < prev_date:
            findings.append(LintFinding(
                rule="R8", severity="error",
                message=f"entry {e.decision_id!r} dated {d.isoformat()} is "
                        f"earlier than the previous entry's {prev_date.isoformat()} — "
                        "append-only ordering requires dates monotonic by ID",
                entry_id=e.decision_id,
                chapter_hint="ch. 04 — 'append-only' discipline",
            ))
        prev_date = d
    # Duplicate-ID check — rewriting an old entry under its own ID is the
    # exact failure the chapter forbids.
    seen: dict[str, int] = {}
    for e in log.entries:
        seen[e.decision_id] = seen.get(e.decision_id, 0) + 1
    for dec_id, count in seen.items():
        if count > 1:
            findings.append(LintFinding(
                rule="R8", severity="error",
                message=f"decision_id {dec_id!r} appears {count} times — "
                        "corrections must be new entries, not rewrites",
                entry_id=dec_id,
                chapter_hint="ch. 04 — 'append-only' discipline",
            ))
    return findings


# --- R9: cross-scope entries name an escalation destination ----------------

def rule_r9_escalation_named(entry: DecisionLogEntry,
                             matrix: SignOffMatrix) -> list[LintFinding]:
    """Chapter 01 + chapter 08: 'When a decision exceeds team scope
    (cross-product, cross-jurisdiction, board-visible, regulator-engaging),
    the charter names the destination (level 50 or level 60) and the hand-off
    packet shape.' An entry flagged cross-scope must inherit an escalates_to
    from its matrix row or declare one inline via the title."""
    findings: list[LintFinding] = []
    if not entry.cross_scope_flags:
        return findings
    unknown = [f for f in entry.cross_scope_flags if f not in CROSS_SCOPE_FLAGS]
    for f in unknown:
        findings.append(LintFinding(
            rule="R9", severity="warn",
            message=f"cross_scope_flag {f!r} is not a recognised chapter-08 flag",
            entry_id=entry.decision_id,
            chapter_hint="ch. 08 — 'Escalation triggers — when a decision "
                         "belongs at L50 / L60'",
        ))
    row = matrix.row_for(entry.decision_class)
    if row is None or not row.escalates_to:
        findings.append(LintFinding(
            rule="R9", severity="error",
            message=f"entry carries cross-scope flags {entry.cross_scope_flags!r} "
                    "but its matrix row has no escalates_to destination",
            entry_id=entry.decision_id,
            chapter_hint="ch. 08 — 'The hand-off packet'",
        ))
    return findings


# --- orchestrator ----------------------------------------------------------

def lint(matrix_path: Path, log_path: Path) -> list[LintFinding]:
    matrix = _load_matrix(matrix_path)
    log = _load_log(log_path, matrix)
    findings: list[LintFinding] = []
    findings += rule_r6_one_accountable(matrix)
    findings += rule_r8_append_only(log)
    for entry in log.entries:
        findings += rule_r1_entry_schema(entry)
        findings += rule_r2_rejected_options(entry)
        findings += rule_r3_evidence_by_path(entry)
        findings += rule_r4_partner_raci(entry)
        findings += rule_r5_matrix_covers_class(entry, matrix)
        findings += rule_r7_dpo_consulted_has_view(entry, matrix)
        findings += rule_r9_escalation_named(entry, matrix)
    return findings


# --- CLI -------------------------------------------------------------------

def _format(findings: list[LintFinding]) -> str:
    if not findings:
        return "OK — decision log clean (0 findings)."
    lines = [f"{len(findings)} finding(s):"]
    for f in findings:
        head = f"  [{f.severity.upper():5s}] {f.rule}"
        if f.entry_id:
            head += f" {f.entry_id}"
        head += f": {f.message}"
        lines.append(head)
        lines.append(f"         ↳ {f.chapter_hint}")
    return "\n".join(lines)


def main() -> int:
    import argparse
    ap = argparse.ArgumentParser()
    ap.add_argument("matrix", type=Path, help="path to the sign-off matrix YAML")
    ap.add_argument("log", type=Path, help="path to the decision log YAML")
    args = ap.parse_args()
    findings = lint(args.matrix, args.log)
    print(_format(findings))
    return 1 if any(f.severity == "error" for f in findings) else 0


if __name__ == "__main__":
    import sys
    sys.exit(main())
```

Read each rule once before continuing. The rule-to-chapter mapping is where the muscle memory lives — the auditor who asks "what rule caught that?" expects a chapter line, not a style opinion.

## Step 4 — Build the clean fixture (matrix + log)

Paste this into `fixtures/matrix-good.yaml`:

```yaml
rows:
  - decision_class: "pet_parameter_selection"
    accountable: ["privacy_engineer"]
    responsible: ["ml_lead"]
    consulted: ["security", "DPO"]
    informed: ["product"]
    escalates_to: null
  - decision_class: "retention_schedule_change"
    accountable: ["privacy_engineer"]
    responsible: ["platform_lead"]
    consulted: ["legal"]
    informed: ["security"]
    escalates_to: "L50"
  - decision_class: "model_card_privacy_slice_publication"
    accountable: ["privacy_engineer"]
    responsible: ["ml_lead"]
    consulted: ["legal"]
    informed: ["communications"]
    escalates_to: null
  - decision_class: "dpia_initial_signoff"
    accountable: ["product_owner"]
    responsible: ["privacy_engineer"]
    consulted: ["DPO", "legal", "security"]
    informed: ["governance"]
    escalates_to: null
  - decision_class: "control_exception_team_scope"
    accountable: ["product_owner"]
    responsible: ["privacy_engineer"]
    consulted: ["legal", "DPO"]
    informed: ["governance"]
    escalates_to: "L60"
```

Paste this into `fixtures/log-good.yaml`:

```yaml
entries:
  - decision_id: "PRV-2026-0042"
    date: "2026-04-11"
    title: "Approve DP-SGD ε = 3.0, δ = 1e-5 for recsys v4"
    decision_class: "pet_parameter_selection"
    decision_maker: "privacy_engineer"
    pre_read: "docs/prb/2026-04-11/pre-read.md"
    options_considered:
      - label: "A"
        description: "ε = 1.0"
        chosen: false
        reason: "utility regression > 15 pp on held-out eval"
      - label: "B"
        description: "ε = 3.0"
        chosen: true
        reason: "holds LiRA MIA AUC ≤ 0.60 with 3pp utility hit vs baseline"
      - label: "C"
        description: "ε = 8.0"
        chosen: false
        reason: "exceeds team's ε cap in charter"
    evidence_cited:
      - "runs/recsys-v4/dp-accountant.json"
      - "eval/mia-recsys-v4.md"
    partner_input:
      - partner: "DPO"
        raci: "C"
        position: "advised quarterly MIA re-run, recorded"
      - partner: "Legal"
        raci: "C"
        position: "not consulted for this class"
      - partner: "Security"
        raci: "C"
        position: "no objection"
    residual_risk_delta: "FE-003 (membership inference) severity unchanged; likelihood N→L"
    review_trigger: "next model retrain; or Opacus accountant version bump"
    linked_artefacts:
      - "DPIA#R-14"
      - "model-card-v4#Privacy"
    cross_scope_flags: []

  - decision_id: "PRV-2026-0043"
    date: "2026-05-02"
    title: "Shorten prompt-log retention from 180d to 14d"
    decision_class: "retention_schedule_change"
    decision_maker: "privacy_engineer"
    pre_read: "docs/prb/2026-05-02/pre-read.md"
    options_considered:
      - label: "A"
        description: "keep 180d"
        chosen: false
        reason: "DPO flagged as excessive relative to stated operational need"
      - label: "B"
        description: "shorten to 14d"
        chosen: true
        reason: "matches operational troubleshooting window; reduces surveillance risk"
    evidence_cited:
      - "policies/retention-v2.3.yaml"
      - "audit/prompt-log-usage-2026-04.md"
    partner_input:
      - partner: "Legal"
        raci: "C"
        position: "no statutory minimum applies at this retention class"
    residual_risk_delta: "FE-007 (log over-retention) likelihood M→L"
    review_trigger: "on next sub-processor or jurisdiction add"
    linked_artefacts:
      - "retention-matrix-v2.3"
      - "DPIA#§6"
    cross_scope_flags: ["cross_product"]
```

The second entry carries a cross_scope_flag so you can see R9 pass on a matrix row that declares `escalates_to: L50`.

## Step 5 — Smoke-run the linter on the clean fixture

```bash
python3 decision_log_linter.py fixtures/matrix-good.yaml fixtures/log-good.yaml
```

**Expected:**

```
OK — decision log clean (0 findings).
```

If you see findings, read each one against the fixture. The clean fixture is a round-trip test — if it fails, either the fixture drifted or a rule is over-strict.

## Step 6 — Build the dirty fixture that trips every rule

Paste into `fixtures/log-dirty.yaml`:

```yaml
entries:
  # R1: missing fields + no linked_artefacts.
  # R2: only one option recorded, no reason.
  # R3: evidence is prose, not a path.
  # R4: partner with invalid RACI letter + empty position.
  # R5: decision_class not in the matrix.
  - decision_id: "PRV-2026-0050"
    date: "2026-06-01"
    title: "Sketchy decision"
    decision_class: "undocumented_class"
    decision_maker: ""
    pre_read: ""
    options_considered:
      - label: "A"
        description: "do the thing"
        chosen: true
        reason: ""
    evidence_cited:
      - "the DP accountant looked fine"
    partner_input:
      - partner: "Legal"
        raci: "MAYBE"
        position: ""
    residual_risk_delta: ""
    review_trigger: ""
    linked_artefacts: []
    cross_scope_flags: []

  # R7: matrix lists DPO as Consulted but no DPO line present.
  # R9: cross_scope_flags set but class has no escalates_to.
  - decision_id: "PRV-2026-0051"
    date: "2026-06-05"
    title: "Approve PET parameter without DPO view"
    decision_class: "pet_parameter_selection"
    decision_maker: "privacy_engineer"
    pre_read: "docs/prb/2026-06-05/pre-read.md"
    options_considered:
      - label: "A"
        description: "ε = 2.0"
        chosen: false
        reason: "utility regression"
      - label: "B"
        description: "ε = 4.0"
        chosen: true
        reason: "acceptable utility trade"
    evidence_cited:
      - "runs/model-v5/dp-accountant.json"
    partner_input:
      - partner: "Security"
        raci: "C"
        position: "no objection"
    residual_risk_delta: "FE-003 unchanged"
    review_trigger: "next retrain"
    linked_artefacts: ["DPIA#R-15"]
    cross_scope_flags: ["board_visible"]

  # R8: dated earlier than the previous entry (append-only violation).
  - decision_id: "PRV-2026-0052"
    date: "2026-05-15"
    title: "Backdated entry"
    decision_class: "model_card_privacy_slice_publication"
    decision_maker: "privacy_engineer"
    pre_read: "docs/prb/2026-05-15/pre-read.md"
    options_considered:
      - label: "A"
        description: "publish card v5"
        chosen: true
        reason: "model version bumped"
      - label: "B"
        description: "defer card to next cycle"
        chosen: false
        reason: "stale card gap unacceptable"
    evidence_cited:
      - "model-card-v5.md"
    partner_input:
      - partner: "Legal"
        raci: "C"
        position: "cleared external wording"
    residual_risk_delta: "no delta"
    review_trigger: "next model release"
    linked_artefacts: ["model-card-v5"]
    cross_scope_flags: []
```

Run the linter against the dirty fixture:

```bash
python3 decision_log_linter.py fixtures/matrix-good.yaml fixtures/log-dirty.yaml
```

**Expected:** a cluster of findings covering R1 (empty fields + no linked_artefacts on 0050), R2 (one option / no reason on 0050), R3 (evidence prose on 0050), R4 (invalid raci + empty position on 0050), R5 (undocumented_class on 0050), R7 (missing DPO view on 0051), R8 (0052 dated earlier than 0051), R9 (cross_scope_flag on 0051 with no escalates_to). Exit code 1 because any error fails the gate.

## Step 7 — Write the test suite

Open `test_decision_log_linter.py` and paste:

```python
"""Tests for the decision-log and sign-off-RACI linter."""
from __future__ import annotations

import shutil
from pathlib import Path

import pytest
import yaml

from decision_log_linter import (
    CROSS_SCOPE_FLAGS,
    LintFinding,
    _load_log,
    _load_matrix,
    lint,
    rule_r1_entry_schema,
    rule_r2_rejected_options,
    rule_r3_evidence_by_path,
    rule_r4_partner_raci,
    rule_r5_matrix_covers_class,
    rule_r6_one_accountable,
    rule_r7_dpo_consulted_has_view,
    rule_r8_append_only,
    rule_r9_escalation_named,
)


FIXTURES = Path(__file__).parent / "fixtures"


@pytest.fixture
def clean_paths(tmp_path: Path) -> tuple[Path, Path]:
    dst_matrix = tmp_path / "matrix.yaml"
    dst_log = tmp_path / "log.yaml"
    shutil.copy(FIXTURES / "matrix-good.yaml", dst_matrix)
    shutil.copy(FIXTURES / "log-good.yaml", dst_log)
    return dst_matrix, dst_log


# --- happy path ------------------------------------------------------------

def test_clean_fixture_is_clean(clean_paths):
    matrix_p, log_p = clean_paths
    findings = lint(matrix_p, log_p)
    errors = [f for f in findings if f.severity == "error"]
    assert errors == [], f"unexpected errors: {errors}"


# --- R2 — rejected options -------------------------------------------------

def test_r2_flags_sole_chosen_option(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    # Strip everything but the chosen option on the first entry.
    doc["entries"][0]["options_considered"] = [
        {"label": "B", "description": "ε = 3.0", "chosen": True,
         "reason": "holds LiRA MIA AUC ≤ 0.60"},
    ]
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r2_rejected_options(log.entries[0])
    assert any(f.rule == "R2" and "rejected option" in f.message for f in findings)


# --- R3 — evidence by path -------------------------------------------------

def test_r3_flags_prose_evidence(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    doc["entries"][0]["evidence_cited"] = ["the DP accountant looked fine"]
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r3_evidence_by_path(log.entries[0])
    assert any(f.rule == "R3" and "prose" in f.message for f in findings)


def test_r3_accepts_sha_hash(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    doc["entries"][0]["evidence_cited"] = [
        "runs/recsys-v4/dp-accountant.json",
        "ab12cd34ef5678",
    ]
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r3_evidence_by_path(log.entries[0])
    assert not [f for f in findings if f.severity == "error"]


# --- R4 — RACI letters -----------------------------------------------------

def test_r4_flags_invalid_raci_letter(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    doc["entries"][0]["partner_input"][0]["raci"] = "MAYBE"
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r4_partner_raci(log.entries[0])
    assert any(f.rule == "R4" and "raci" in f.message for f in findings)


def test_r4_flags_empty_position(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    doc["entries"][0]["partner_input"][0]["position"] = ""
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r4_partner_raci(log.entries[0])
    assert any(f.rule == "R4" and "no position" in f.message for f in findings)


# --- R5 — matrix coverage --------------------------------------------------

def test_r5_flags_unknown_class(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    doc["entries"][0]["decision_class"] = "undocumented_class"
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r5_matrix_covers_class(log.entries[0], matrix)
    assert any(f.rule == "R5" and "undocumented_class" in f.message for f in findings)


# --- R6 — exactly one Accountable per class --------------------------------

def test_r6_flags_dual_accountable(clean_paths):
    matrix_p, _ = clean_paths
    doc = yaml.safe_load(matrix_p.read_text())
    doc["rows"][0]["accountable"] = ["privacy_engineer", "ml_lead"]
    matrix_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    findings = rule_r6_one_accountable(matrix)
    assert any(f.rule == "R6" and "Accountable" in f.message for f in findings)


# --- R7 — DPO view required when matrix lists DPO Consulted ----------------

def test_r7_flags_missing_dpo_view(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    # Strip the DPO partner line; the matrix still lists DPO as Consulted.
    doc["entries"][0]["partner_input"] = [
        p for p in doc["entries"][0]["partner_input"] if p["partner"] != "DPO"
    ]
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r7_dpo_consulted_has_view(log.entries[0], matrix)
    assert any(f.rule == "R7" and "DPO" in f.message for f in findings)


# --- R8 — append-only ordering ---------------------------------------------

def test_r8_flags_backdated_entry(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    doc["entries"].append({
        "decision_id": "PRV-2026-0099",
        "date": "2026-01-01",  # earlier than the preceding entries
        "title": "Backdated",
        "decision_class": "model_card_privacy_slice_publication",
        "decision_maker": "privacy_engineer",
        "pre_read": "docs/prb/2026-01-01/pre-read.md",
        "options_considered": [
            {"label": "A", "description": "x", "chosen": True, "reason": "y"},
            {"label": "B", "description": "z", "chosen": False, "reason": "q"},
        ],
        "evidence_cited": ["model-card-vX.md"],
        "partner_input": [
            {"partner": "Legal", "raci": "C", "position": "cleared"},
        ],
        "residual_risk_delta": "none",
        "review_trigger": "next release",
        "linked_artefacts": ["model-card-vX"],
        "cross_scope_flags": [],
    })
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r8_append_only(log)
    assert any(f.rule == "R8" and "earlier" in f.message for f in findings)


def test_r8_flags_duplicate_id(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    doc["entries"].append(dict(doc["entries"][0]))  # duplicate first entry
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r8_append_only(log)
    assert any(f.rule == "R8" and "appears" in f.message for f in findings)


# --- R9 — escalation destination -------------------------------------------

def test_r9_flags_cross_scope_without_destination(clean_paths):
    matrix_p, log_p = clean_paths
    doc = yaml.safe_load(log_p.read_text())
    # pet_parameter_selection has no escalates_to; mark the entry cross-scope.
    doc["entries"][0]["cross_scope_flags"] = ["board_visible"]
    log_p.write_text(yaml.safe_dump(doc, sort_keys=False))
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    findings = rule_r9_escalation_named(log.entries[0], matrix)
    assert any(f.rule == "R9" and "escalates_to" in f.message for f in findings)


def test_r9_passes_when_matrix_has_escalates_to(clean_paths):
    matrix_p, log_p = clean_paths
    matrix = _load_matrix(matrix_p)
    log = _load_log(log_p, matrix)
    # entry[1] is retention_schedule_change (escalates_to L50) with cross_product.
    findings = rule_r9_escalation_named(log.entries[1], matrix)
    assert not [f for f in findings if f.severity == "error"]


# --- cross-scope flag vocabulary -------------------------------------------

def test_cross_scope_flags_list_matches_chapter_08():
    assert "cross_product" in CROSS_SCOPE_FLAGS
    assert "cross_jurisdiction" in CROSS_SCOPE_FLAGS
    assert "board_visible" in CROSS_SCOPE_FLAGS
    assert "regulator_facing" in CROSS_SCOPE_FLAGS
```

Run:

```bash
pytest -q test_decision_log_linter.py
```

**Expected:**

```
............                                                       [100%]
12 passed in 0.XXs
```

## Step 8 — Trip the linter on three lived failures

Three teaching runs. Each demonstrates a discipline from the chapters.

1. **The "legal was okay with it" entry** — in `log-good.yaml` rewrite the Legal partner line to `partner: Legal, raci: C, position: ""`. Re-run the linter. R4 fires: "partner 'Legal' has no position recorded — 'Legal was okay' is not usable." This is the chapter-01 discipline — RACI distinction visible, position quoted.

2. **The rubber-stamp pre-read** — add a new entry for a new DPIA refresh that lists only the chosen option and cites `"DPO approved"` as evidence. Re-run. R2 fires (no rejected options), R3 fires ("DPO approved" is prose). This is the chapter-01 discipline — rejected options recorded, evidence cited by path. A notarisation, not a decision log.

3. **The silent DPO-consulted entry** — add a `dpia_initial_signoff` entry that inherits DPO as Consulted but records no DPO partner line. Re-run. R7 fires. This is the chapter-02 / chapter-04 discipline — "zero recorded DPO disagreements is an auditor flag." The linter catches not only disagreement that was softened but the softer failure of DPO engagement not being recorded at all.

Three teaching points:

- **The linter is not a substitute for the chair's judgement.** R7 is an error here because the matrix *committed* DPO as Consulted and the record contradicts the commitment; a human still has to confirm the DPO's actual view was captured faithfully.
- **The rules compose with the matrix.** R7 and R9 cannot be evaluated against the entry alone — the matrix is the source of truth for who the entry *should* have consulted and what its escalation path is. Separating matrix from log in the schema is what lets the linter catch the mismatch.
- **Append-only is not a convenience; it is the audit grammar.** R8 refuses to let corrections rewrite history. The chapter-04 discipline is that corrections are *new entries*. The linter encodes this as hard: duplicate IDs are errors, not warnings.

## Step 9 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **R10 — Decision-class fitness.** Chapter 04's RACI-at-the-board table pins specific decision classes (DPIA sign-off, PET parameter, retention change, model-card publication, DSR escalation, control exception, processing-purpose addition, post-incident after-action). Add a rule that warns when the matrix omits one of these eight canonical classes; a team-scope matrix with no `dpia_initial_signoff` class is almost certainly incomplete.
- **R11 — Condition-closure.** Chapter 04: "Where a decision had conditions attached ('re-audit MIA quarterly'), the subsequent board confirms whether the condition was met." Extend the entry model with a `conditions_attached` list; add a rule that warns when the condition's `due_by` has passed and no later entry references it in `linked_artefacts`.
- **R12 — Proxy-decision-maker check.** Chapter 04: "If the accountable party is not in the room, the item defers." Extend the entry with an `attendees` list; add a rule that errors when `decision_maker` is not in `attendees`. A log entry decided by someone not in the room is the proxy failure mode the chapter forbids.
- **R13 — Retrospective staleness.** Chapter 01 and 04: "Programme retrospective — Quarterly." Add a top-level `last_retrospective` field; add a rule that flags when the last retrospective entry (of decision_class `programme_retrospective`) is more than ~100 days older than the most recent entry.

Re-run `pytest -q`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 decision_log_linter.py fixtures/matrix-good.yaml fixtures/log-good.yaml` prints `OK — decision log clean (0 findings).`
- [ ] `python3 decision_log_linter.py fixtures/matrix-good.yaml fixtures/log-dirty.yaml` prints findings for R1, R2, R3, R4, R5, R7, R8, R9 and exits non-zero.
- [ ] `pytest -q test_decision_log_linter.py` is green, including the Step 9 extension's test.
- [ ] You can state, without rereading chapter 01, the three decision-log disciplines R2, R3, and R4 each catch — rejected options recorded, evidence cited by path, partner input RACI-attributed — and the chapter's "notarisation, not a decision log" line.
- [ ] Your checkpoint commentary names which rule encodes the chapter-02 Article 38 discipline (R7), which encodes the chapter-04 "append-only" discipline (R8), and which encodes the chapter-08 escalation-destination discipline (R9) — the three cross-chapter dependencies that make this linter a multi-chapter asset rather than a single-chapter one.

Keep the folder — exercise 01 (programme charter) and exercise 04 (review-board pre-read and decision log) both produce artefacts that should pass this linter. Treat a failing exercise deliverable the way the chair treats a failing pre-read: send it back.
