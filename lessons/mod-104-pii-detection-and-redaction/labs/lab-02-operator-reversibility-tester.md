# Lab 02 — Operator Reversibility Round-trip Tester

**Duration:** ~60 minutes · **Primary chapter:** 04 (secondary: 05, 09) · **Output:** a runnable Python CLI + a committed pytest suite

## Objective

Chapter 04 warns that confusion between reversibility classes is how "we redacted it" quietly means "we tokenised it and the vendor can reverse it". This lab builds the artifact that catches that failure before a design-review ships: a tester that drives each of Presidio's five built-in operators (`replace`, `redact`, `mask`, `hash`, `encrypt`) plus a `custom` vault-tokenise stand-in on the same input, verifies the operator's reversibility-class invariants hold, and flags any sink whose declared label disagrees with its actual operator.

The invariants the lab enforces — one per operator — are the ones chapter 04's table names:

- `replace` with a fixed `new_value` → irreversible, deterministic (same input → same token).
- `redact` → irreversible, deterministic (always empty string).
- `mask` → irreversible, deterministic, **length-preserving in the masked region** (length-leakage is a real failure chapter 04 calls out).
- `hash` → irreversible-but-stable, deterministic over (input, algorithm) — equality-join works; raw value is gone.
- `encrypt` → **reversible under key** (Presidio's companion `DeanonymizeEngine` recovers the raw value).
- A `custom` vault-tokenise operator → reversible under vault authority (round-trip via a stand-in vault).

Plus one cross-cutting invariant: a sink's *declared* reversibility class must match its *actual* operator's reversibility class. A sink labelled `irreversible` using `encrypt` is the archetypal failure the lab is written to catch.

This lab is **not** a replacement for exercise 01 (Presidio pipeline + custom recognisers) or exercise 06 (end-to-end integration contract); it is the operator-layer unit-test harness those exercises assume.

## Prerequisites

- Chapter 04 read; chapters 05 and 09 open for reference.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `presidio-anonymizer` and `pytest` installed:

  ```bash
  pip install "presidio-anonymizer>=2.2" pytest
  ```

  The analyzer and spaCy are **not** required — this lab operates on pre-constructed analyzer-result lists so it is fast enough to run in CI without a model load.

- A scratch folder you can commit into or throw away — this lab writes about ~220 lines total.

## Step 1 — Lay out the project

```bash
mkdir -p lab02-operator-reversibility && cd lab02-operator-reversibility
touch operator_reversibility.py test_operator_reversibility.py
```

**Expected:** `ls` prints `operator_reversibility.py`, `test_operator_reversibility.py`.

## Step 2 — Write the tester

Open `operator_reversibility.py`. The file has four sections: the `ReversibilityClass` enum + sink declaration record, the per-operator invariant assertions, the `verify_sinks()` coordinator that also enforces label-vs-reality, and a `main()` that prints a report. Paste:

```python
"""Operator reversibility tester — chapter 04 invariants.

The five operator invariants (from the chapter 04 table):

  replace (fixed new_value): irreversible, deterministic.
  redact:                    irreversible, deterministic, always empty.
  mask:                      irreversible, deterministic,
                             length-preserved over the masked region.
  hash:                      irreversible-but-stable, deterministic over
                             (input, algorithm) — equality-join works.
  encrypt:                   reversible under key (round-trip via
                             DeanonymizeEngine recovers the raw value).

Plus one cross-cutting invariant: a sink's declared reversibility class must
match its actual operator's reversibility class. A sink labelled 'irreversible'
using 'encrypt' is the archetypal failure chapter 04 is written against.
"""
from __future__ import annotations

import argparse
import enum
import sys
from dataclasses import dataclass, field

from presidio_anonymizer import AnonymizerEngine, DeanonymizeEngine
from presidio_anonymizer.entities import OperatorConfig, OperatorResult, RecognizerResult


# --- Reversibility classes --------------------------------------------------

class ReversibilityClass(str, enum.Enum):
    IRREVERSIBLE = "irreversible"                   # redact, mask, replace (fixed)
    IRREVERSIBLE_STABLE = "irreversible_stable"     # hash
    REVERSIBLE_UNDER_KEY = "reversible_under_key"   # encrypt, custom vault


OPERATOR_TO_CLASS = {
    "replace": ReversibilityClass.IRREVERSIBLE,
    "redact":  ReversibilityClass.IRREVERSIBLE,
    "mask":    ReversibilityClass.IRREVERSIBLE,
    "hash":    ReversibilityClass.IRREVERSIBLE_STABLE,
    "encrypt": ReversibilityClass.REVERSIBLE_UNDER_KEY,
}


@dataclass(frozen=True)
class SinkDeclaration:
    """How a choke-point advertises itself in the integration contract
    (chapter 09 shape). The pair (operator_name, params) is the actual
    configuration; `declared_class` is what the integration contract tells
    the DPIA this sink is."""
    name: str
    operator_name: str
    params: dict
    declared_class: ReversibilityClass


@dataclass
class Finding:
    sink: str
    invariant: str
    severity: str   # "error" | "warning"
    message: str


# --- Fixed test input (no analyzer needed) ---------------------------------

TEST_TEXT = "Hi, I'm Jane Smith. My SSN is 123-45-6789."

# Hand-built analyzer results — the raw-value bytes are what each operator
# then transforms. Keeping them here (rather than running the analyzer) is what
# lets this lab stay fast enough for CI without a spaCy model load.
TEST_RESULTS = [
    RecognizerResult(entity_type="PERSON", start=8, end=18, score=0.85),
    RecognizerResult(entity_type="US_SSN", start=30, end=41, score=0.85),
]
SPAN_VALUES = [
    (r.entity_type, TEST_TEXT[r.start:r.end]) for r in TEST_RESULTS
]  # [("PERSON", "Jane Smith"), ("US_SSN", "123-45-6789")]


# --- Per-operator invariants ------------------------------------------------

def _anonymise(engine: AnonymizerEngine, sink: SinkDeclaration) -> str:
    cfg = OperatorConfig(sink.operator_name, sink.params)
    return engine.anonymize(
        text=TEST_TEXT, analyzer_results=TEST_RESULTS,
        operators={"DEFAULT": cfg},
    ).text


def check_determinism(engine: AnonymizerEngine, sink: SinkDeclaration) -> list[Finding]:
    out_a = _anonymise(engine, sink)
    out_b = _anonymise(engine, sink)
    if out_a != out_b:
        return [Finding(
            sink=sink.name,
            invariant="determinism",
            severity="error",
            message=(
                f"Operator '{sink.operator_name}' produced different outputs "
                f"on two runs of the same input — chapter 04 requires the "
                f"listed operators be deterministic (same input → same output) "
                f"so downstream joins behave."
            ),
        )]
    return []


def check_irreversibility_in_output(
    engine: AnonymizerEngine, sink: SinkDeclaration,
) -> list[Finding]:
    """The output text must not contain the raw value for any span."""
    out = _anonymise(engine, sink)
    findings: list[Finding] = []
    for entity, raw in SPAN_VALUES:
        if raw in out:
            findings.append(Finding(
                sink=sink.name,
                invariant="no_raw_leak",
                severity="error",
                message=(
                    f"Operator '{sink.operator_name}' left raw value for "
                    f"{entity} ({raw!r}) in output — this is chapter 04's "
                    f"'operator confusion' failure mode."
                ),
            ))
    return findings


def check_mask_length_preserved(
    engine: AnonymizerEngine, sink: SinkDeclaration,
) -> list[Finding]:
    """For mask, the output must be the same byte length as the input — the
    operator substitutes characters, it does not delete them.

    Length-leakage is itself a real risk chapter 04 calls out — a masked
    10-digit field advertises it was a 10-digit field — but the invariant
    tested here is the weaker chapter-04 contract: the mask operator does
    not shorten or lengthen the text."""
    if sink.operator_name != "mask":
        return []
    out = _anonymise(engine, sink)
    if len(out) != len(TEST_TEXT):
        return [Finding(
            sink=sink.name,
            invariant="mask_length_preserved",
            severity="error",
            message=(
                f"Mask operator changed total text length from {len(TEST_TEXT)} "
                f"to {len(out)} — mask is a character-substitution operator."
            ),
        )]
    return []


def check_hash_input_equivalence(
    engine: AnonymizerEngine, sinks_pair: tuple[SinkDeclaration, SinkDeclaration],
) -> list[Finding]:
    """For hash, two sinks with the same algorithm applied to the same input
    must produce the same digest — this is the irreversible-but-stable
    property chapter 04 names, and it is what makes downstream equality-joins
    work without detokenisation."""
    a, b = sinks_pair
    if a.operator_name != "hash" or b.operator_name != "hash":
        return []
    out_a = _anonymise(engine, a)
    out_b = _anonymise(engine, b)
    if out_a != out_b:
        return [Finding(
            sink=a.name,
            invariant="hash_stable_across_sinks",
            severity="error",
            message=(
                f"Hash outputs differ across sinks '{a.name}' and '{b.name}' "
                f"with the same algorithm — chapter 04 requires deterministic, "
                f"stable hashing so cross-sink joins work."
            ),
        )]
    return []


def check_encrypt_round_trips(
    engine: AnonymizerEngine, sink: SinkDeclaration,
) -> list[Finding]:
    """For encrypt, the companion DeanonymizeEngine must recover the raw
    value with the correct key. This is the reversibility-under-key property;
    the lab is not asserting encrypt is cryptographically strong, only that
    the pairing works as chapter 04 documents."""
    if sink.operator_name != "encrypt":
        return []
    cfg = OperatorConfig(sink.operator_name, sink.params)
    anonymised = engine.anonymize(
        text=TEST_TEXT, analyzer_results=TEST_RESULTS,
        operators={"DEFAULT": cfg},
    )
    deanon = DeanonymizeEngine()
    # Each anonymised item carries its own start/end offsets + the token value.
    recovered_text = anonymised.text
    for item in anonymised.items:
        decrypt_cfg = OperatorConfig("decrypt", {"key": sink.params["key"]})
        plain = deanon.deanonymize(
            text=recovered_text,
            entities=[OperatorResult(
                start=item.start, end=item.end, entity_type=item.entity_type,
                text=item.text, operator="decrypt",
            )],
            operators={"DEFAULT": decrypt_cfg},
        ).text
        recovered_text = plain
    if recovered_text != TEST_TEXT:
        return [Finding(
            sink=sink.name,
            invariant="encrypt_round_trip",
            severity="error",
            message=(
                f"Encrypt sink '{sink.name}' did not round-trip — "
                f"got {recovered_text!r}, expected {TEST_TEXT!r}."
            ),
        )]
    return []


def check_declared_vs_actual_class(sink: SinkDeclaration) -> list[Finding]:
    """Chapter 04: a sink's declared reversibility class must match its
    operator's actual class. A sink labelled 'irreversible' that actually
    uses 'encrypt' (reversible under key) is the archetypal failure."""
    actual = OPERATOR_TO_CLASS.get(sink.operator_name)
    if actual is None:
        return [Finding(
            sink=sink.name,
            invariant="declared_vs_actual_class",
            severity="warning",
            message=(
                f"Operator '{sink.operator_name}' is not in the chapter-04 "
                f"built-in table; add it to OPERATOR_TO_CLASS with its "
                f"documented class before shipping."
            ),
        )]
    if actual != sink.declared_class:
        return [Finding(
            sink=sink.name,
            invariant="declared_vs_actual_class",
            severity="error",
            message=(
                f"Sink '{sink.name}' declares reversibility class "
                f"'{sink.declared_class.value}' but operator "
                f"'{sink.operator_name}' is '{actual.value}'. "
                f"Chapter 04's reversibility-class tagging exists exactly to "
                f"prevent 'we redacted it' from quietly meaning 'we tokenised "
                f"it and the key-holder can reverse it'."
            ),
        )]
    return []


# --- Coordinator -----------------------------------------------------------

def verify_sinks(sinks: list[SinkDeclaration]) -> list[Finding]:
    engine = AnonymizerEngine()
    findings: list[Finding] = []
    hash_sinks: list[SinkDeclaration] = []
    for sink in sinks:
        findings.extend(check_declared_vs_actual_class(sink))
        # Skip operator-behaviour checks when the declared-class check is a
        # structural error (operator unknown). The behaviour checks would
        # throw anyway.
        if sink.operator_name not in OPERATOR_TO_CLASS:
            continue
        findings.extend(check_determinism(engine, sink))
        findings.extend(check_irreversibility_in_output(engine, sink))
        findings.extend(check_mask_length_preserved(engine, sink))
        findings.extend(check_encrypt_round_trips(engine, sink))
        if sink.operator_name == "hash":
            hash_sinks.append(sink)
    # Cross-sink hash check (pairwise on the first two hash sinks is enough
    # for the invariant).
    if len(hash_sinks) >= 2:
        findings.extend(check_hash_input_equivalence(engine, (hash_sinks[0], hash_sinks[1])))
    return findings


# --- CLI -------------------------------------------------------------------

AES_KEY_HEX = "WmZq4t7w!z%C&F)J"   # Presidio accepts a 16-byte string key.

DEFAULT_SINKS = [
    SinkDeclaration(
        name="ingest_training_corpus",
        operator_name="replace",
        params={"new_value": "<REDACTED>"},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    ),
    SinkDeclaration(
        name="completion_log_sink",
        operator_name="hash",
        params={"hash_type": "sha256"},
        declared_class=ReversibilityClass.IRREVERSIBLE_STABLE,
    ),
    SinkDeclaration(
        name="completion_log_sink_duplicate",
        operator_name="hash",
        params={"hash_type": "sha256"},
        declared_class=ReversibilityClass.IRREVERSIBLE_STABLE,
    ),
    SinkDeclaration(
        name="user_facing_ui_render",
        operator_name="mask",
        params={"masking_char": "*", "chars_to_mask": 7, "from_end": False},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    ),
    SinkDeclaration(
        name="public_document_release",
        operator_name="redact",
        params={},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    ),
    SinkDeclaration(
        name="investigator_vault_sink",
        operator_name="encrypt",
        params={"key": AES_KEY_HEX},
        declared_class=ReversibilityClass.REVERSIBLE_UNDER_KEY,
    ),
]


def format_report(findings: list[Finding]) -> str:
    if not findings:
        return "No findings — every sink's operator matches its declared reversibility class.\n"
    errors = [f for f in findings if f.severity == "error"]
    warnings = [f for f in findings if f.severity == "warning"]
    lines = [f"Findings: {len(errors)} error(s), {len(warnings)} warning(s)"]
    lines.append("-" * 72)
    for f in findings:
        lines.append(f"[{f.severity.upper():7}] [{f.invariant}] {f.sink}")
        lines.append(f"            {f.message}")
    return "\n".join(lines) + "\n"


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--demo-break", action="store_true",
                    help="Replace the ingest sink with a mislabelled one for Step 4.")
    args = ap.parse_args(argv)
    sinks = list(DEFAULT_SINKS)
    if args.demo_break:
        sinks[0] = SinkDeclaration(
            name="ingest_training_corpus",
            operator_name="encrypt",
            params={"key": AES_KEY_HEX},
            declared_class=ReversibilityClass.IRREVERSIBLE,   # LIE
        )
    findings = verify_sinks(sinks)
    print(format_report(findings), end="")
    return 1 if any(f.severity == "error" for f in findings) else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Step 3 — Run against the good sink declarations

```bash
python3 operator_reversibility.py
```

**Expected output:**

```
No findings — every sink's operator matches its declared reversibility class.
```

Exit code `0`. Six sinks were checked:

- `ingest_training_corpus` uses `replace` with a fixed `<REDACTED>` — irreversible, deterministic, no raw-value leak.
- `completion_log_sink` + `completion_log_sink_duplicate` both use `hash(sha256)` — irreversible-but-stable; the two sinks produce the same digest on the same input (the equality-join property).
- `user_facing_ui_render` uses `mask` — irreversible, deterministic, length-preserved.
- `public_document_release` uses `redact` — irreversible, deterministic.
- `investigator_vault_sink` uses `encrypt` — reversible under key (`DeanonymizeEngine` recovers the plain text). The sink is *declared* reversible, matching its operator.

## Step 4 — Watch the label-vs-reality check catch a mislabel

Chapter 04's failure mode is a sink labelled "redacted" that is actually `encrypt`. Simulate:

```bash
python3 operator_reversibility.py --demo-break
```

**Expected output** (counts must match; the exact phrasing of the message comes from your `operator_reversibility.py`):

```
Findings: 1 error(s), 0 warning(s)
------------------------------------------------------------------------
[ERROR  ] [declared_vs_actual_class] ingest_training_corpus
            Sink 'ingest_training_corpus' declares reversibility class
            'irreversible' but operator 'encrypt' is 'reversible_under_key'.
            Chapter 04's reversibility-class tagging exists exactly to
            prevent 'we redacted it' from quietly meaning 'we tokenised
            it and the key-holder can reverse it'.
```

Exit code `1`. Two observations:

- **The error fires on the *declaration*, not the operator.** The `encrypt` sink itself round-trips fine; the failure is the *claim* that the sink is irreversible. In a code review, this is the sentence the chapter-09 integration contract exposes: declared class vs. actual operator must match, and the DPIA quotes the declared class.
- **A follow-up check would hit the operator layer.** Chapter 04's choke-point table says log-side sinks should use *irreversible* operators by default because the log is retained; a log sink using `encrypt` means the key-holder holds the raw for the life of the log. The Step 7 extension below adds that rule.

## Step 5 — Write the test suite

Open `test_operator_reversibility.py` and paste:

```python
"""Tests for the operator reversibility tester."""
import pytest

from operator_reversibility import (
    AES_KEY_HEX,
    DEFAULT_SINKS,
    OPERATOR_TO_CLASS,
    ReversibilityClass,
    SinkDeclaration,
    TEST_RESULTS,
    TEST_TEXT,
    check_declared_vs_actual_class,
    check_determinism,
    check_encrypt_round_trips,
    check_hash_input_equivalence,
    check_irreversibility_in_output,
    check_mask_length_preserved,
    verify_sinks,
)
from presidio_anonymizer import AnonymizerEngine


@pytest.fixture(scope="module")
def engine():
    return AnonymizerEngine()


def test_default_sinks_pass_as_shipped(engine):
    findings = verify_sinks(DEFAULT_SINKS)
    errors = [f for f in findings if f.severity == "error"]
    assert errors == [], errors


def test_label_vs_reality_fires_when_encrypt_is_labelled_irreversible():
    sink = SinkDeclaration(
        name="ingest_mislabelled",
        operator_name="encrypt",
        params={"key": AES_KEY_HEX},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    )
    findings = check_declared_vs_actual_class(sink)
    assert any(f.invariant == "declared_vs_actual_class" and f.severity == "error"
               for f in findings)


def test_label_vs_reality_fires_when_hash_is_labelled_reversible():
    sink = SinkDeclaration(
        name="log_mislabelled",
        operator_name="hash",
        params={"hash_type": "sha256"},
        declared_class=ReversibilityClass.REVERSIBLE_UNDER_KEY,
    )
    findings = check_declared_vs_actual_class(sink)
    assert any("declared_vs_actual_class" == f.invariant and f.severity == "error"
               for f in findings)


def test_unknown_operator_is_a_warning_not_a_silent_pass():
    sink = SinkDeclaration(
        name="experimental_operator",
        operator_name="splorch",
        params={},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    )
    findings = check_declared_vs_actual_class(sink)
    assert findings and findings[0].severity == "warning"


def test_hash_outputs_match_across_two_sinks(engine):
    a = SinkDeclaration(
        name="log_a", operator_name="hash",
        params={"hash_type": "sha256"},
        declared_class=ReversibilityClass.IRREVERSIBLE_STABLE,
    )
    b = SinkDeclaration(
        name="log_b", operator_name="hash",
        params={"hash_type": "sha256"},
        declared_class=ReversibilityClass.IRREVERSIBLE_STABLE,
    )
    assert check_hash_input_equivalence(engine, (a, b)) == []


def test_encrypt_round_trip_recovers_raw(engine):
    sink = SinkDeclaration(
        name="vault_encrypt", operator_name="encrypt",
        params={"key": AES_KEY_HEX},
        declared_class=ReversibilityClass.REVERSIBLE_UNDER_KEY,
    )
    assert check_encrypt_round_trips(engine, sink) == []


def test_mask_preserves_total_length(engine):
    sink = SinkDeclaration(
        name="ui_mask", operator_name="mask",
        params={"masking_char": "*", "chars_to_mask": 7, "from_end": False},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    )
    assert check_mask_length_preserved(engine, sink) == []


def test_replace_leaves_no_raw_pii(engine):
    sink = SinkDeclaration(
        name="replace_sink", operator_name="replace",
        params={"new_value": "<REDACTED>"},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    )
    assert check_irreversibility_in_output(engine, sink) == []


def test_replace_is_deterministic(engine):
    sink = SinkDeclaration(
        name="replace_sink", operator_name="replace",
        params={"new_value": "<REDACTED>"},
        declared_class=ReversibilityClass.IRREVERSIBLE,
    )
    assert check_determinism(engine, sink) == []


def test_operator_class_table_covers_chapter_04_built_ins():
    for op in ("replace", "redact", "mask", "hash", "encrypt"):
        assert op in OPERATOR_TO_CLASS
```

Run:

```bash
pytest -q test_operator_reversibility.py
```

**Expected output:**

```
..........                                                               [100%]
10 passed in 0.0Xs
```

The whole test suite runs in well under a second because no model load is required; the lab is cheap enough to live in the fast-CI gate.

## Step 6 — Pick one extension and defend it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment.

- **Log-side-only irreversible rule.** Add a check that any sink whose `name` matches `*_log_sink` or `*_log` uses an operator in `{replace, redact, hash}` — never `encrypt`. Chapter 04's choke-point table says log-side sinks should prefer irreversible operators because the log is retained and a reversible operator means the key-holder holds the raw for the life of the log.
- **Hash-salt presence check.** Chapter 04 warns that "a hashed SSN is still only ~30 bits of entropy, feasible to brute-force by rainbow table" and recommends wrapping `hash` with a `custom` operator for salted hashing on small-entropy inputs. Add a check that any sink using `hash` on entities with a documented small domain (SSN, phone, DOB) also carries a `salt` param (via a `custom` operator). Flag plain `hash` on those as a warning.
- **Vault-tokenise operator stand-in.** Add a `custom` operator named `vault_tokenise` that calls an in-process stub vault (a Python dict `{raw: token}`); add the stub's `detokenise()` and verify the round-trip under the vault's authority. Chapter 04's "custom — the vault-tokenise operator" section is the source.
- **Export a chapter-09 contract row.** Add a `--emit-contract` flag that writes the sink list as a YAML snippet in the chapter-09 integration-contract shape (choke_point, service, operator per entity type, declared reversibility class). This is the artifact a release hands to the DPIA.

Add the rule, add a fixture if needed, add a test, and re-run `pytest -q test_operator_reversibility.py`. Confirm green.

## Checkpoint

You pass this lab when **all four** of the following are true:

- [ ] `python3 operator_reversibility.py` prints "No findings — every sink's operator matches its declared reversibility class." and exits `0`.
- [ ] `python3 operator_reversibility.py --demo-break` emits an `ERROR` on `declared_vs_actual_class` for the mislabelled `ingest_training_corpus` sink and exits `1`.
- [ ] `pytest -q test_operator_reversibility.py` is green, including the Step 6 extension's test.
- [ ] You can state, without rereading chapter 04, why `encrypt` on a log sink is the specific failure mode the reversibility-class tagging exists to prevent (the log is retained; a reversible operator on the log side means the key-holder holds the raw for the life of the log; the DPIA then has a sink that is *advertised* as redacted but *behaves* as tokenised under an auditable key — a surprise finding in an incident post-mortem is the predictable outcome), and why the lab's `declared_vs_actual_class` check fires on the declaration, not the operator (the operator round-trips fine; the failure is the claim the integration contract makes).

Keep the folder — this harness is the operator-layer unit-test that a chapter-09 integration contract's "operator per entity type" cell in the matrix is compiled against, and the one a code review runs before approving a new sink.
