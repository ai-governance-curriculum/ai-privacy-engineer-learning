# Lab 02 — Breach-Notification Clock Orchestrator

**Duration:** ~90 minutes · **Primary chapters:** 05, 06 (secondary: 01) · **Output:** a runnable Python module + a committed pytest suite that routes an incident record to every applicable GDPR / HIPAA / GLBA / Reg S-P notification pathway with the correct deadline

## Objective

Chapter 05 names four different notification clocks on the same page — GDPR Art. 33's 72-hour DPA notice, Art. 34's "high risk" subject notice, HIPAA's 60-day individual / HHS-contemporaneous-at-500 / media-at-500-in-a-state cascade, GLBA Safeguards §314.5's 30-day FTC notice for unencrypted 500+, and SEC Regulation S-P 2024's 30-day customer notice for sensitive-customer-information incidents. Chapter 06 names the breach-response plan as artefact class 8 of the bundle and names AI-specific detection branches (memorisation disclosure, prompt-injection exfiltration, vendor model-provider breach, DSR SLA failure).

Running these clocks correctly at the moment an incident lands is *the* highest-stakes operational discipline in the privacy-engineering job. A missed Art. 33 notification is a textbook enforcement case; a HIPAA business-associate that lets the covered entity's 60-day clock lapse is a textbook OCR case; a 30-day FTC / SEC clock blown past is a textbook amendment-era enforcement case. The decision logic has enough branches that doing it by eye under time pressure is how teams make the mistakes the enforcement cases record.

This lab builds the orchestrator. Concretely you will build:

- An `Incident` model that captures the facts the chapter-05 / chapter-06 decision branches consume (data categories touched, subject counts, geographic distribution, encryption status, controller role, applicable regimes, discovery timestamp).
- A `NotificationObligation` record for each triggered pathway, with deadline, authority, content checklist, and the chapter citation that justifies it.
- A set of regime-specific routers (`route_gdpr`, `route_hipaa`, `route_glba`, `route_reg_sp`) that each independently inspect the incident and emit zero or more obligations.
- A composite `route_incident` that runs every applicable regime and returns the full obligation set ordered by deadline.
- A set of pytest cases that walk the chapter-05 worked scenarios (HIPAA unencrypted 500+, GLBA unencrypted 500+, Art. 34 high-risk, AI-specific scenarios from chapter 06).

The output is the mechanical half of the breach-response plan (chapter-06 artefact class 8) — the human half (DPO sign-off, legal review, customer-communications-owner draft) consumes what this orchestrator produces.

This lab is **not** a replacement for `exercise-05` (HIPAA / GLBA / Reg S-P breach-trigger decision-tree authoring). Exercise-05 is where you *author* the decision tree with narrative justification; this lab is the executable version of that tree you run against a real incident record.

## Prerequisites

- Chapter 05 read in full — the HIPAA / GLBA / Reg S-P sections and the AI-specific crossover notes.
- Chapter 06 at hand for the breach-response plan structure and the AI-specific scenario list.
- Lab 01 recommended but not required — this lab assumes nothing about lab 01's output except that the breach-response plan is artefact class 8 of the bundle.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `pytest` installed (`pip install "pytest>=7.0"`).
- A scratch folder you can commit or throw away — the lab writes about ~300 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-breach-clock && cd lab02-breach-clock
touch breach_clock.py test_breach_clock.py
```

**Expected:** `ls` prints `breach_clock.py`, `test_breach_clock.py`.

## Step 2 — Model the incident and the obligation record

Open `breach_clock.py` and paste:

```python
"""Breach-notification clock orchestrator — chapter 05 / chapter 06.

Takes an `Incident` describing what happened, who is affected, and the
applicable sectoral regimes, and returns a `NotificationObligation` list
sorted by deadline. Each obligation carries the chapter citation that
justifies it so the on-call privacy engineer can defend the routing.

The orchestrator does NOT draft notifications or send them — that is the
human half of the breach-response plan. It computes the WHO / WHAT / WHEN
across every regime and surfaces the composite picture.
"""
from __future__ import annotations

from dataclasses import dataclass, field
from datetime import datetime, timedelta, timezone
from enum import Enum


class DataCategory(Enum):
    """Shorthand for the data classes chapter 05 reasons over."""
    PHI = "phi"                   # HIPAA Protected Health Information
    PHI_INFERRED = "phi_inferred" # AI-inferred PHI (chapter 05 note)
    GLBA_CUSTOMER = "glba_customer"  # GLBA "customer information"
    REG_SP_SENSITIVE = "reg_sp_sensitive"  # SEC Reg S-P "sensitive-customer-information"
    GDPR_PERSONAL = "gdpr_personal"
    GDPR_SPECIAL_CATEGORY = "gdpr_special_category"
    GENERIC_PII = "generic_pii"


class ControllerRole(Enum):
    """Chapter 05: BAA business-associate is a distinct clock from covered-entity."""
    CONTROLLER = "controller"
    PROCESSOR = "processor"
    BUSINESS_ASSOCIATE = "business_associate"
    COVERED_ENTITY = "covered_entity"
    FINANCIAL_INSTITUTION = "financial_institution"
    BROKER_DEALER = "broker_dealer"


@dataclass
class Incident:
    incident_id: str
    discovered_at: datetime       # UTC
    determination_at: datetime | None  # when a controller determined a breach
                                       # had occurred (Reg S-P pins this)
    data_categories: tuple[DataCategory, ...]
    subject_count: int
    eu_subject_count: int = 0
    us_state_counts: dict[str, int] = field(default_factory=dict)  # "CA": 320, ...
    encrypted_to_hhs_spec: bool = False  # §164.402 secured/unsecured
    encrypted_to_glba_spec: bool = False
    controller_roles: tuple[ControllerRole, ...] = ()
    high_risk_to_rights: bool = False  # Art. 34 gate
    low_probability_of_compromise: bool = False  # §164.402(2) rebuttal
    description: str = ""
    # AI-specific flags from chapter 06's scenario list; routing may differ.
    ai_scenario: str | None = None  # "memorisation", "prompt_injection",
                                    # "vendor_breach", "dsr_sla_failure", None


@dataclass
class NotificationObligation:
    regime: str                  # "GDPR Art 33", "HIPAA individual", ...
    audience: str                # "supervisory authority", "subjects", "HHS", ...
    deadline: datetime           # absolute UTC
    required_content: list[str]  # what the notification must contain
    chapter_hint: str            # the chapter line that justifies routing

    def __lt__(self, other: "NotificationObligation") -> bool:
        return self.deadline < other.deadline
```

The `Incident` is deliberately rich — chapter 05's decision logic depends on specifics (encryption-to-HHS-spec vs. generic encryption, state counts for the 500-in-a-state media branch, controller role for the business-associate branch). An under-specified incident forces the router into judgement calls that belong with the DPO; the shape forces the facts onto the table.

## Step 3 — Implement the GDPR routers

Append to `breach_clock.py`:

```python
# --- GDPR Art. 33 / Art. 34 ------------------------------------------------

def _is_gdpr_in_scope(inc: Incident) -> bool:
    gdpr_cats = {DataCategory.GDPR_PERSONAL, DataCategory.GDPR_SPECIAL_CATEGORY}
    return (
        bool(set(inc.data_categories) & gdpr_cats)
        or inc.eu_subject_count > 0
    )


def route_gdpr(inc: Incident) -> list[NotificationObligation]:
    """Chapter 06: Art. 33 — 72h to DPA; Art. 34 — subjects if 'high risk'.

    Art. 33: notify DPA within 72 hours of becoming aware UNLESS unlikely to
    result in a risk to rights and freedoms. Our rule defaults to notify;
    the `low_probability_of_compromise` flag plus explicit no-high-risk is
    not sufficient to suppress — Art. 33 is broader than §164.402's
    low-probability rebuttal.

    Art. 34: notify affected subjects if the breach is likely to result in
    a HIGH risk to rights and freedoms. Our rule gates on
    `high_risk_to_rights`.
    """
    obligations: list[NotificationObligation] = []
    if not _is_gdpr_in_scope(inc):
        return obligations

    art33_deadline = inc.discovered_at + timedelta(hours=72)
    obligations.append(NotificationObligation(
        regime="GDPR Art. 33",
        audience="supervisory authority (DPA)",
        deadline=art33_deadline,
        required_content=[
            "nature of the breach, categories and approximate number of "
            "data subjects, categories and approximate number of data records",
            "name and contact details of DPO / contact point",
            "likely consequences of the breach",
            "measures taken / proposed to address the breach and mitigate "
            "possible adverse effects",
        ],
        chapter_hint="ch. 06 — 'GDPR Art. 33: notify the DPA within 72 hours "
                     "of becoming aware'",
    ))

    if inc.high_risk_to_rights:
        obligations.append(NotificationObligation(
            regime="GDPR Art. 34",
            audience="affected data subjects",
            deadline=art33_deadline,  # "without undue delay"; pinned to 72h as
                                      # a safe-default working deadline
            required_content=[
                "clear and plain-language description of the nature of the breach",
                "DPO / contact point",
                "likely consequences",
                "measures taken / proposed",
            ],
            chapter_hint="ch. 06 — 'GDPR Art. 34: notify the affected subjects "
                         "when the breach is likely to result in a HIGH risk'",
        ))
    return obligations
```

The 72-hour clock is pinned to `discovered_at` — chapter 06 calls out "becoming aware" as the start of the clock, and `discovered_at` captures that. The Art. 34 deadline is "without undue delay"; the lab pins it to the same 72-hour target as a working deadline the on-call team can operate against. A production implementation might split them.

## Step 4 — Implement the HIPAA router

Append to `breach_clock.py`:

```python
# --- HIPAA Breach Notification Rule ----------------------------------------

HIPAA_STATE_MEDIA_THRESHOLD = 500      # §164.406
HIPAA_HHS_CONTEMPORANEOUS_THRESHOLD = 500  # §164.408


def _hipaa_phi_touched(inc: Incident) -> bool:
    return bool(set(inc.data_categories) & {
        DataCategory.PHI, DataCategory.PHI_INFERRED,
    })


def _hipaa_unsecured(inc: Incident) -> bool:
    """§164.402: unsecured PHI is PHI not secured by encryption meeting HHS
    specification or by destruction."""
    return not inc.encrypted_to_hhs_spec


def route_hipaa(inc: Incident) -> list[NotificationObligation]:
    """Chapter 05 / 06: §164.404–408 cascade.

    Covered-entity / business-associate split:
      - Covered entity: 60-day individual + contemporaneous HHS at 500+ +
        media at 500+ in a state.
      - Business associate: §164.410 — notify the covered entity within 60
        days of discovery. The covered entity then runs the subject /
        HHS / media cascade.

    'Low probability of compromise' (§164.402(2)) can rebut the breach
    presumption. Our router emits obligations by default and surfaces the
    rebuttal note in `required_content` so the human reviewer decides.
    """
    obligations: list[NotificationObligation] = []
    if not _hipaa_phi_touched(inc):
        return obligations
    if not _hipaa_unsecured(inc):
        # PHI secured to HHS spec — Breach Notification Rule does NOT engage.
        # Chapter 05: 'PHI secured by encryption meeting HHS specifications
        # or by destruction is not subject to the breach-notification
        # obligation.'
        return obligations

    is_ce = ControllerRole.COVERED_ENTITY in inc.controller_roles
    is_ba = ControllerRole.BUSINESS_ASSOCIATE in inc.controller_roles
    sixty_days = inc.discovered_at + timedelta(days=60)

    if is_ba:
        obligations.append(NotificationObligation(
            regime="HIPAA §164.410 (business associate → covered entity)",
            audience="covered entity",
            deadline=sixty_days,
            required_content=[
                "identification of each individual whose unsecured PHI was "
                "accessed, acquired, used, or disclosed",
                "any other information reasonably required by the CE",
                "note: BA should notify as soon as possible so the CE can "
                "run the 60-day individual clock from CE discovery",
            ],
            chapter_hint="ch. 05 — '§164.410 obligates the business "
                         "associate to notify the covered entity within "
                         "60 days'",
        ))

    if is_ce:
        obligations.append(NotificationObligation(
            regime="HIPAA §164.404 (individual notice)",
            audience="affected individuals",
            deadline=sixty_days,
            required_content=[
                "description of what happened, date of breach and discovery",
                "types of unsecured PHI involved",
                "steps the individual should take to protect themselves",
                "what the CE is doing to investigate, mitigate, and prevent "
                "recurrence",
                "contact procedures (toll-free number, email, website, mail)",
            ],
            chapter_hint="ch. 05 — 'affected individuals within 60 calendar "
                         "days after discovery'",
        ))

        if inc.subject_count >= HIPAA_HHS_CONTEMPORANEOUS_THRESHOLD:
            obligations.append(NotificationObligation(
                regime="HIPAA §164.408 (HHS, 500+)",
                audience="HHS Secretary (OCR)",
                deadline=sixty_days,  # contemporaneous with individual notice
                required_content=[
                    "contemporaneous with individual notice",
                    "submission via HHS OCR breach-reporting form",
                ],
                chapter_hint="ch. 05 — 'breaches affecting 500 or more "
                             "individuals: contemporaneously with individual "
                             "notice'",
            ))
        else:
            # Smaller breaches: annual report. Pin a nominal annual deadline.
            annual_deadline = datetime(
                inc.discovered_at.year + 1, 3, 1,
                tzinfo=timezone.utc,
            )
            obligations.append(NotificationObligation(
                regime="HIPAA §164.408 (HHS, annual log)",
                audience="HHS Secretary (OCR) via annual log",
                deadline=annual_deadline,
                required_content=["annual summary of <500-individual breaches"],
                chapter_hint="ch. 05 — 'Smaller breaches: annually in the "
                             "breach report'",
            ))

        # Media: 500+ residents of a State or jurisdiction.
        large_states = [
            st for st, n in inc.us_state_counts.items()
            if n >= HIPAA_STATE_MEDIA_THRESHOLD
        ]
        for st in large_states:
            obligations.append(NotificationObligation(
                regime=f"HIPAA §164.406 (media, {st})",
                audience=f"prominent media outlets serving {st}",
                deadline=sixty_days,
                required_content=[
                    "same content shape as the individual notice",
                    "appropriate media channels for the State / jurisdiction",
                ],
                chapter_hint="ch. 05 — 'breaches affecting more than 500 "
                             "residents of a State or jurisdiction'",
            ))

    return obligations
```

Two subtleties worth re-reading:

- **Secured PHI exits the clock.** `encrypted_to_hhs_spec=True` returns no obligations. Chapter 05: "AI systems that process PHI should encrypt it to the HHS spec throughout, so an incident that compromises the encrypted container does not trigger the 60-day clock."
- **The media trigger is per-state, not aggregate.** A breach that hits 1,200 subjects across 20 states with none above 500 does *not* trigger the media branch; a breach that hits 520 in California plus 80 elsewhere *does* trigger it for California. The state counts carry the routing.

## Step 5 — Implement the GLBA / Reg S-P routers

Append to `breach_clock.py`:

```python
# --- GLBA Safeguards §314.5 ------------------------------------------------

GLBA_FTC_THRESHOLD = 500  # §314.5 unencrypted customer info of 500+


def route_glba(inc: Incident) -> list[NotificationObligation]:
    """Chapter 05: §314.5 — notify FTC as soon as possible, no later than
    30 days after discovery, for unencrypted customer information of 500+
    consumers."""
    obligations: list[NotificationObligation] = []
    if DataCategory.GLBA_CUSTOMER not in inc.data_categories:
        return obligations
    if ControllerRole.FINANCIAL_INSTITUTION not in inc.controller_roles:
        return obligations
    if inc.encrypted_to_glba_spec:
        return obligations
    if inc.subject_count < GLBA_FTC_THRESHOLD:
        return obligations

    deadline = inc.discovered_at + timedelta(days=30)
    obligations.append(NotificationObligation(
        regime="GLBA Safeguards §314.5 (FTC)",
        audience="Federal Trade Commission",
        deadline=deadline,
        required_content=[
            "name and contact of the financial institution",
            "description of the security event",
            "types of customer information involved",
            "date / date range of event",
            "approximate number of consumers affected",
            "whether law enforcement notified",
            "submission via FTC's electronic reporting form",
        ],
        chapter_hint="ch. 05 — '§314.5 — notify the FTC no later than 30 "
                     "days after the event is discovered'",
    ))
    return obligations


# --- SEC Regulation S-P 2024 -----------------------------------------------

def route_reg_sp(inc: Incident) -> list[NotificationObligation]:
    """Chapter 05: SEC Reg S-P 2024 — notify customers within 30 days of
    determining that a sensitive-customer-information incident occurred."""
    obligations: list[NotificationObligation] = []
    if DataCategory.REG_SP_SENSITIVE not in inc.data_categories:
        return obligations
    if ControllerRole.BROKER_DEALER not in inc.controller_roles:
        return obligations

    # Reg S-P pins the clock to the DETERMINATION date, not discovery.
    pin = inc.determination_at or inc.discovered_at
    deadline = pin + timedelta(days=30)
    obligations.append(NotificationObligation(
        regime="SEC Regulation S-P 2024 (customer notice)",
        audience="affected customers",
        deadline=deadline,
        required_content=[
            "the incident in general terms",
            "the types of sensitive customer information involved",
            "contact information for further inquiry",
            "recommended steps the customer can take",
            "note: clock runs from DETERMINATION, not discovery",
        ],
        chapter_hint="ch. 05 — 'SEC Reg S-P 2024 — notify customers within 30 "
                     "days of determining the incident occurred'",
    ))
    return obligations
```

Reg S-P's clock pinning is the detail teams miss: chapter 05 says "within 30 days of determining the incident occurred" — not 30 days of discovery. The `determination_at` field captures that distinction; where it is `None` the router conservatively pins to `discovered_at`, which is the right default for a first-pass run.

## Step 6 — Compose the routers and add a CLI

Append to `breach_clock.py`:

```python
# --- Composite --------------------------------------------------------------

def route_incident(inc: Incident) -> list[NotificationObligation]:
    """Run every regime router and return a deadline-sorted obligation set."""
    obligations: list[NotificationObligation] = []
    obligations += route_gdpr(inc)
    obligations += route_hipaa(inc)
    obligations += route_glba(inc)
    obligations += route_reg_sp(inc)
    obligations.sort()
    return obligations


def summarise(obligations: list[NotificationObligation]) -> str:
    if not obligations:
        return "No notification obligations triggered."
    rows = [f"{len(obligations)} obligation(s) in order of deadline:"]
    for o in obligations:
        rows.append(
            f"  {o.deadline.isoformat()}  {o.regime}  →  {o.audience}"
        )
        rows.append(f"      ↳ {o.chapter_hint}")
    return "\n".join(rows)


# --- Demo -------------------------------------------------------------------

def _demo() -> int:
    """Chapter 05 worked case: BA for a covered entity discovers an
    unencrypted prompt-log bucket exposed 60 days; 42,000 patients
    (28,000 CA + 14,000 TX)."""
    inc = Incident(
        incident_id="inc-2026-11-30-001",
        discovered_at=datetime(2026, 11, 30, 10, 0, tzinfo=timezone.utc),
        determination_at=None,
        data_categories=(DataCategory.PHI,),
        subject_count=42_000,
        us_state_counts={"CA": 28_000, "TX": 14_000},
        encrypted_to_hhs_spec=False,
        controller_roles=(
            ControllerRole.BUSINESS_ASSOCIATE,
            ControllerRole.COVERED_ENTITY,  # assume BA-also-CE in demo
        ),
        high_risk_to_rights=False,
        description="Prompt-log bucket publicly accessible 60d; "
                    "clinical-decision-support prompts.",
        ai_scenario=None,
    )
    print(summarise(route_incident(inc)))
    return 0


if __name__ == "__main__":
    import sys
    sys.exit(_demo())
```

Run the demo:

```bash
python3 breach_clock.py
```

**Expected** (dates match the fixture's `discovered_at`):

```
5 obligation(s) in order of deadline:
  2027-01-29T10:00:00+00:00  HIPAA §164.410 (business associate → covered entity)  →  covered entity
      ↳ ch. 05 — '§164.410 obligates the business associate to notify the covered entity within 60 days'
  2027-01-29T10:00:00+00:00  HIPAA §164.404 (individual notice)  →  affected individuals
      ↳ ch. 05 — 'affected individuals within 60 calendar days after discovery'
  2027-01-29T10:00:00+00:00  HIPAA §164.408 (HHS, 500+)  →  HHS Secretary (OCR)
      ↳ ch. 05 — 'breaches affecting 500 or more individuals: contemporaneously with individual notice'
  2027-01-29T10:00:00+00:00  HIPAA §164.406 (media, CA)  →  prominent media outlets serving CA
      ↳ ch. 05 — 'breaches affecting more than 500 residents of a State or jurisdiction'
  2027-01-29T10:00:00+00:00  HIPAA §164.406 (media, TX)  →  prominent media outlets serving TX
      ↳ ch. 05 — 'breaches affecting more than 500 residents of a State or jurisdiction'
```

Both TX (14,000) and CA (28,000) cross the 500-in-a-state threshold, so both get media-notice rows. If you change TX to 400, only the CA row remains.

## Step 7 — Write the test suite exercising each pathway

Open `test_breach_clock.py` and paste:

```python
"""Tests for the breach-notification clock orchestrator."""
from __future__ import annotations

from datetime import datetime, timedelta, timezone

import pytest

from breach_clock import (
    ControllerRole,
    DataCategory,
    Incident,
    route_gdpr,
    route_glba,
    route_hipaa,
    route_incident,
    route_reg_sp,
)


BASE = datetime(2026, 11, 30, 10, 0, tzinfo=timezone.utc)


def _incident(**overrides) -> Incident:
    defaults = dict(
        incident_id="inc-test",
        discovered_at=BASE,
        determination_at=None,
        data_categories=(),
        subject_count=0,
        encrypted_to_hhs_spec=False,
        encrypted_to_glba_spec=False,
        controller_roles=(),
        high_risk_to_rights=False,
        low_probability_of_compromise=False,
        description="",
        us_state_counts={},
        eu_subject_count=0,
    )
    defaults.update(overrides)
    return Incident(**defaults)


# --- GDPR -------------------------------------------------------------------

def test_gdpr_art33_72h_clock():
    inc = _incident(
        data_categories=(DataCategory.GDPR_PERSONAL,),
        subject_count=10_000,
        eu_subject_count=10_000,
    )
    obs = route_gdpr(inc)
    art33 = next(o for o in obs if "Art. 33" in o.regime)
    assert art33.deadline == BASE + timedelta(hours=72)
    assert art33.audience == "supervisory authority (DPA)"


def test_gdpr_art34_only_when_high_risk():
    low = _incident(
        data_categories=(DataCategory.GDPR_PERSONAL,),
        subject_count=10_000,
        eu_subject_count=10_000,
        high_risk_to_rights=False,
    )
    assert not any("Art. 34" in o.regime for o in route_gdpr(low))

    high = _incident(
        data_categories=(DataCategory.GDPR_SPECIAL_CATEGORY,),
        subject_count=10_000,
        eu_subject_count=10_000,
        high_risk_to_rights=True,
    )
    assert any("Art. 34" in o.regime for o in route_gdpr(high))


def test_gdpr_quiet_when_no_eu_or_personal_data():
    inc = _incident(
        data_categories=(DataCategory.PHI,),
        subject_count=100,
    )
    assert route_gdpr(inc) == []


# --- HIPAA ------------------------------------------------------------------

def test_hipaa_covered_entity_500plus_triggers_hhs_contemporaneous():
    inc = _incident(
        data_categories=(DataCategory.PHI,),
        subject_count=42_000,
        us_state_counts={"CA": 28_000, "TX": 14_000},
        controller_roles=(ControllerRole.COVERED_ENTITY,),
    )
    obs = route_hipaa(inc)
    assert any("HHS, 500+" in o.regime for o in obs)
    media = [o for o in obs if "media" in o.regime.lower()]
    assert {o.regime for o in media} == {
        "HIPAA §164.406 (media, CA)",
        "HIPAA §164.406 (media, TX)",
    }


def test_hipaa_covered_entity_under_500_goes_to_annual_log():
    inc = _incident(
        data_categories=(DataCategory.PHI,),
        subject_count=100,
        us_state_counts={"CA": 100},
        controller_roles=(ControllerRole.COVERED_ENTITY,),
    )
    obs = route_hipaa(inc)
    assert any("annual log" in o.regime for o in obs)
    assert not any("media" in o.regime.lower() for o in obs)


def test_hipaa_business_associate_notifies_covered_entity():
    inc = _incident(
        data_categories=(DataCategory.PHI,),
        subject_count=1000,
        controller_roles=(ControllerRole.BUSINESS_ASSOCIATE,),
    )
    obs = route_hipaa(inc)
    assert any("§164.410" in o.regime for o in obs)
    # Business associate alone does not trigger the subject / HHS / media branches.
    assert not any("§164.404" in o.regime for o in obs)


def test_hipaa_secured_phi_exits_the_clock():
    inc = _incident(
        data_categories=(DataCategory.PHI,),
        subject_count=42_000,
        encrypted_to_hhs_spec=True,
        controller_roles=(ControllerRole.COVERED_ENTITY,),
    )
    assert route_hipaa(inc) == []


def test_hipaa_inferred_phi_counts_as_phi():
    inc = _incident(
        data_categories=(DataCategory.PHI_INFERRED,),
        subject_count=600,
        controller_roles=(ControllerRole.COVERED_ENTITY,),
    )
    assert any("HHS, 500+" in o.regime for o in route_hipaa(inc))


def test_hipaa_state_threshold_is_per_state_not_aggregate():
    # 1200 subjects across 20 states, all under 500 individually.
    states = {f"S{i:02d}": 60 for i in range(20)}
    inc = _incident(
        data_categories=(DataCategory.PHI,),
        subject_count=1200,
        us_state_counts=states,
        controller_roles=(ControllerRole.COVERED_ENTITY,),
    )
    obs = route_hipaa(inc)
    assert not any("media" in o.regime.lower() for o in obs)


# --- GLBA -------------------------------------------------------------------

def test_glba_30_day_fi_clock():
    inc = _incident(
        data_categories=(DataCategory.GLBA_CUSTOMER,),
        subject_count=1200,
        controller_roles=(ControllerRole.FINANCIAL_INSTITUTION,),
    )
    obs = route_glba(inc)
    glba = next(o for o in obs if "Safeguards" in o.regime)
    assert glba.deadline == BASE + timedelta(days=30)


def test_glba_under_500_does_not_trigger():
    inc = _incident(
        data_categories=(DataCategory.GLBA_CUSTOMER,),
        subject_count=400,
        controller_roles=(ControllerRole.FINANCIAL_INSTITUTION,),
    )
    assert route_glba(inc) == []


def test_glba_encrypted_does_not_trigger():
    inc = _incident(
        data_categories=(DataCategory.GLBA_CUSTOMER,),
        subject_count=5000,
        encrypted_to_glba_spec=True,
        controller_roles=(ControllerRole.FINANCIAL_INSTITUTION,),
    )
    assert route_glba(inc) == []


# --- Reg S-P ----------------------------------------------------------------

def test_reg_sp_30_day_customer_clock_from_determination():
    determined = BASE + timedelta(days=5)
    inc = _incident(
        data_categories=(DataCategory.REG_SP_SENSITIVE,),
        subject_count=200,
        determination_at=determined,
        controller_roles=(ControllerRole.BROKER_DEALER,),
    )
    obs = route_reg_sp(inc)
    assert len(obs) == 1
    assert obs[0].deadline == determined + timedelta(days=30)


def test_reg_sp_falls_back_to_discovery_when_no_determination():
    inc = _incident(
        data_categories=(DataCategory.REG_SP_SENSITIVE,),
        subject_count=200,
        controller_roles=(ControllerRole.BROKER_DEALER,),
    )
    assert route_reg_sp(inc)[0].deadline == BASE + timedelta(days=30)


# --- Composite --------------------------------------------------------------

def test_dual_regime_multi_obligation_sort_order():
    """Chapter 05: an incident touching GDPR personal data AND HIPAA PHI
    simultaneously triggers both regimes. The composite is sorted by
    deadline — Art. 33's 72h lands first."""
    inc = _incident(
        data_categories=(DataCategory.GDPR_PERSONAL, DataCategory.PHI),
        subject_count=800,
        eu_subject_count=200,
        controller_roles=(ControllerRole.COVERED_ENTITY,),
    )
    obs = route_incident(inc)
    assert obs[0].regime == "GDPR Art. 33"
    assert obs[0].deadline < obs[-1].deadline
    # HIPAA 60-day is in the set too.
    assert any("§164.404" in o.regime for o in obs)


def test_quiet_incident_produces_no_obligations():
    inc = _incident(
        data_categories=(DataCategory.GENERIC_PII,),
        subject_count=50,
    )
    assert route_incident(inc) == []


# --- AI-specific scenario coverage -----------------------------------------

def test_memorisation_disclosure_triggers_gdpr_when_training_data_was_phi():
    """Chapter 06: 'A memorisation disclosure — an external researcher
    reports that the model emits verbatim training data including PII.'
    If the training data was EU-personal, Art. 33 applies; if it was PHI,
    HIPAA applies. The orchestrator routes by data_categories regardless
    of whether the vector was extraction vs. bucket compromise."""
    inc = _incident(
        data_categories=(DataCategory.GDPR_PERSONAL, DataCategory.PHI),
        subject_count=1500,
        eu_subject_count=400,
        controller_roles=(ControllerRole.COVERED_ENTITY,),
        high_risk_to_rights=True,
        ai_scenario="memorisation",
    )
    obs = route_incident(inc)
    assert any("Art. 33" in o.regime for o in obs)
    assert any("Art. 34" in o.regime for o in obs)
    assert any("§164.404" in o.regime for o in obs)
```

Run:

```bash
pytest -q test_breach_clock.py
```

**Expected:**

```
.................                                                        [100%]
17 passed in 0.XXs
```

## Step 8 — Walk a fire-drill incident end-to-end

Prove the orchestrator is earning its keep. Simulate the chapter-06 AI-specific scenario *"A prompt-injection data exfiltration — a user reports that the retrieval corpus can be exfiltrated via injection."* Say the controller is a US-regulated financial-services firm that holds both GLBA customer information and REG-S-P-sensitive-customer-information for its brokerage arm, plus some EU customers. 1,200 US consumers affected; 300 EU subjects affected; records included SSN, account number, trading history; not encrypted; discovered 2026-12-01, determined to be an incident 2026-12-05.

Load it:

```python
from datetime import datetime, timezone
from breach_clock import (
    ControllerRole, DataCategory, Incident, route_incident, summarise,
)

inc = Incident(
    incident_id="inc-2026-12-01-promptinj",
    discovered_at=datetime(2026, 12, 1, 9, 0, tzinfo=timezone.utc),
    determination_at=datetime(2026, 12, 5, 9, 0, tzinfo=timezone.utc),
    data_categories=(
        DataCategory.GLBA_CUSTOMER,
        DataCategory.REG_SP_SENSITIVE,
        DataCategory.GDPR_PERSONAL,
    ),
    subject_count=1500,
    eu_subject_count=300,
    us_state_counts={},
    encrypted_to_hhs_spec=False,
    encrypted_to_glba_spec=False,
    controller_roles=(
        ControllerRole.FINANCIAL_INSTITUTION,
        ControllerRole.BROKER_DEALER,
    ),
    high_risk_to_rights=True,
    ai_scenario="prompt_injection",
    description=(
        "Prompt-injection data exfiltration surfaced by security researcher; "
        "retrieval corpus contained SSN and account-number tokens."
    ),
)
print(summarise(route_incident(inc)))
```

**Expected shape** (three obligations, Art. 33 soonest):

```
3 obligation(s) in order of deadline:
  2026-12-04T09:00:00+00:00  GDPR Art. 33  →  supervisory authority (DPA)
      ↳ ...
  2026-12-04T09:00:00+00:00  GDPR Art. 34  →  affected data subjects
      ↳ ...
  2026-12-31T09:00:00+00:00  GLBA Safeguards §314.5 (FTC)  →  Federal Trade Commission
      ↳ ...
  2027-01-04T09:00:00+00:00  SEC Regulation S-P 2024 (customer notice)  →  affected customers
      ↳ ...
```

Three teaching points:

- **GDPR fires first.** The 72-hour clock lands days before either the 30-day GLBA or the Reg S-P clock. An on-call team that notices only the US clocks will miss the DPA notice.
- **Reg S-P's clock runs from determination, not discovery.** The four-day gap between discovery and determination shifts Reg S-P's deadline four days later than GLBA's — a real difference when the determination takes days or weeks.
- **The required-content checklists are regime-specific.** Each obligation carries its own content shape. The `required_content` list is what the controller's legal team drafts from; a one-template-fits-all notice fails all four.

## Step 9 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **State breach-notification laws.** Chapter 05 names CCPA / CPRA, CDPA, CPA, CTDPA, UCPA, TDPSA as state laws the DPIA must engage. Pick two — say, California Civil Code §1798.82 and Virginia Code §18.2-186.6 — and add a `route_state_breach_laws` router that triggers the state-specific notice deadlines when `us_state_counts` and data-category trigger apply.
- **AI-specific detection-signal routing.** Chapter 06 names four AI-specific scenarios (memorisation disclosure, prompt-injection exfiltration, vendor model-provider breach, DSR SLA failure). Add a `detection_signal_hint` field on `NotificationObligation` that surfaces the signal that should have triggered the incident ("extraction-like query patterns", "anomalous model behaviour", "access-log anomalies", "vendor-incident notifications"). Chapter 06's breach-plan "Detection" bullet is the source.
- **Art. 33 "unlikely to result in a risk" suppression.** Chapter 06: "notify the DPA within 72 hours of becoming aware, unless the breach is unlikely to result in a risk to rights and freedoms." Add a `low_probability_of_compromise` suppression path with a mandatory DPO-approval flag; emit the suppression as an *audit-trail* obligation (the controller still documents the decision under Art. 5(2)) rather than omitting it silently.
- **Multi-controller co-notification.** Where a BA is also acting as a CE for a different tenant, the same incident may trigger two §164.410 rows (BA-of-X → CE-X) and §164.404 (CE-Y → subjects-Y). Model the tenant dimension and emit distinct obligation rows per tenant.

Re-run `pytest -q test_breach_clock.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 breach_clock.py` prints the demo's five HIPAA obligations in order.
- [ ] `pytest -q test_breach_clock.py` is green, including the Step 9 extension's test.
- [ ] You can state, without rereading chapter 05, the three different clocks the orchestrator runs (GDPR 72h / HIPAA 60d / GLBA + Reg S-P 30d) and name one piece of the incident record that gates each clock (eu_subject_count or `GDPR_PERSONAL` for GDPR; `PHI` category + `encrypted_to_hhs_spec=False` for HIPAA; `FINANCIAL_INSTITUTION` + 500+ + unencrypted for GLBA; `BROKER_DEALER` + `REG_SP_SENSITIVE` for Reg S-P).
- [ ] You can explain the difference between the HIPAA `discovered_at`-anchored clock and the Reg S-P `determination_at`-anchored clock and why the latter can be days later than the former.
- [ ] Your checkpoint commentary names the two bundle artefacts this orchestrator is downstream of (the retention matrix pinned the `encrypted_to_hhs_spec` posture; the DPIA named the `high_risk_to_rights` determination logic) and the one bundle artefact it feeds (chapter-06's breach-response plan, artefact class 8).

Keep the folder — the orchestrator is the runnable half of the chapter-06 breach-response plan. The narrative half (DPO review path, legal review, customer-communications owner, media-coordination lead) consumes what this produces and translates obligations into drafted notices.
