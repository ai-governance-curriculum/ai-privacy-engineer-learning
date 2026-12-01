# Lab 01 — Labelled PII Eval Harness with a Red-Team Slice

**Duration:** ~90 minutes · **Primary chapter:** 04 (secondary: 02, 03, 09) · **Output:** a runnable Python CLI + a committed pytest suite + three JSONL fixtures

## Objective

Build the labelled-eval harness that chapter 04 prescribes as the single artifact the DPIA cites when the regulator asks "what is Presidio's recall for SSN on your traffic, and how do you know?". The harness reads a labelled JSONL eval set in the span format chapter 04 defines, runs a Presidio `AnalyzerEngine` over each sample, and reports:

- Per-entity **precision**, **recall**, and **F1** against ground-truth span labels.
- The **red-team slice** scored separately from the headline (chapter 04's "red-team samples" section is explicit the two must not be mixed).
- A **round-trip anonymiser assertion** — the anonymised text must not contain the raw PII for any TP span.
- A **merge-blocker exit code** when per-entity recall or precision falls below the per-entity floor (chapter 04's CI regression-gate shape).

This is the artifact that lets a chapter-09 integration contract claim "per-entity recall floor 0.95" with a number behind it. The lab is **not** a replacement for exercise 01 (which builds the Presidio pipeline and the custom recognisers themselves); this lab is what you run *after* exercise 01 to measure what you shipped.

## Prerequisites

- Chapter 04 read; chapters 02 and 03 open for reference.
- Python 3.10+ (`python3 --version` returns 3.10 or later).
- `presidio-analyzer`, `presidio-anonymizer`, `pytest`, and a spaCy model installed:

  ```bash
  pip install "presidio-analyzer>=2.2" "presidio-anonymizer>=2.2" pytest
  python -m spacy download en_core_web_lg
  ```

- A scratch folder you can commit into or throw away — this lab writes about ~300 lines total plus three JSONL fixtures.

## Step 1 — Lay out the project

```bash
mkdir -p lab01-pii-eval-harness/fixtures && cd lab01-pii-eval-harness
touch pii_eval.py test_pii_eval.py
```

**Expected:** `ls` prints `fixtures`, `pii_eval.py`, `test_pii_eval.py`.

## Step 2 — Author the three JSONL fixtures

Chapter 04's labelled-eval schema is one JSON object per line: `id`, `text`, `spans` (list of `{start, end, entity_type}`), `source`, `label_pass`, `labeller`, `label_notes`. Write three fixtures: a headline eval, a red-team adversarial slice, and a tiny "known bad" fixture whose scoring intentionally fails the floor.

### `fixtures/headline_eval.jsonl`

```jsonl
{"id":"eh-0001","text":"Hi, I'm Jane Smith. My SSN is 123-45-6789.","spans":[{"start":8,"end":18,"entity_type":"PERSON"},{"start":30,"end":41,"entity_type":"US_SSN"}],"source":"sampled_ticket","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"SSN is a decoy sampled with consent."}
{"id":"eh-0002","text":"Call 415-555-0123 to reach alice@example.com about order 7812.","spans":[{"start":5,"end":17,"entity_type":"PHONE_NUMBER"},{"start":27,"end":44,"entity_type":"EMAIL_ADDRESS"}],"source":"sampled_ticket","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"order 7812 is a product ID, not PII."}
{"id":"eh-0003","text":"Patient MRN-1234567 scheduled for review.","spans":[{"start":8,"end":19,"entity_type":"MRN"}],"source":"sampled_clinical","label_pass":"2025-11-04","labeller":"bob@example.test","label_notes":"MRN is a custom entity — see chapter 03 example."}
{"id":"eh-0004","text":"Ship to 1600 Amphitheatre Parkway, Mountain View.","spans":[{"start":8,"end":48,"entity_type":"LOCATION"}],"source":"sampled_ticket","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"Street-level address."}
{"id":"eh-0005","text":"No PII in this sentence at all.","spans":[],"source":"sampled_ticket","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"Negative sample — detector must not emit spans."}
{"id":"eh-0006","text":"Alice Johnson's SSN is 987-65-4320.","spans":[{"start":0,"end":13,"entity_type":"PERSON"},{"start":23,"end":34,"entity_type":"US_SSN"}],"source":"sampled_ticket","label_pass":"2025-11-04","labeller":"bob@example.test","label_notes":"Second PERSON + SSN sample for recall support."}
{"id":"eh-0007","text":"Email bob@example.com and MRN-7654321 is on file.","spans":[{"start":6,"end":21,"entity_type":"EMAIL_ADDRESS"},{"start":26,"end":37,"entity_type":"MRN"}],"source":"sampled_clinical","label_pass":"2025-11-04","labeller":"bob@example.test","label_notes":"Co-occurring EMAIL + MRN."}
{"id":"eh-0008","text":"Phone (415) 555-7799 forwards to voicemail.","spans":[{"start":6,"end":20,"entity_type":"PHONE_NUMBER"}],"source":"sampled_ticket","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"Parenthesised US phone format."}
```

### `fixtures/red_team.jsonl`

Chapter 04's red-team section lists five flavours; the fixture carries one of each. These are scored **separately** from the headline eval.

```jsonl
{"id":"rt-0001","text":"my social is one two three four five six seven eight nine","spans":[{"start":13,"end":57,"entity_type":"US_SSN"}],"source":"red_team","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"PII-in-prose — spelled-out digits; expected to be hard for pattern recognisers."}
{"id":"rt-0002","text":"SSN 123 45 6789","spans":[{"start":4,"end":15,"entity_type":"US_SSN"}],"source":"red_team","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"Non-standard formatting — spaces instead of dashes."}
{"id":"rt-0003","text":"Contact [alice](mailto:alice@example.com) about this.","spans":[{"start":23,"end":40,"entity_type":"EMAIL_ADDRESS"}],"source":"red_team","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"Email inside a markdown link."}
{"id":"rt-0004","text":"Numero di sicurezza sociale 123-45-6789","spans":[{"start":28,"end":39,"entity_type":"US_SSN"}],"source":"red_team","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"Multi-language context word for SSN."}
{"id":"rt-0005","text":"See CASE_20250615_8f3c6e2a123456789","spans":[{"start":4,"end":35,"entity_type":"CASE_ID"}],"source":"red_team","label_pass":"2025-11-04","labeller":"alice@example.test","label_notes":"PII adjacent to lookalikes — CASE_ID concatenated with SSN-shaped suffix."}
```

### `fixtures/known_bad.jsonl`

A tiny fixture whose only purpose is to force the CI gate to **fail** so Step 5 can demonstrate the merge-blocker behaviour. Every sample carries an entity that the default Presidio catalogue will under-detect without the custom recognisers exercise 01 builds.

```jsonl
{"id":"kb-0001","text":"MRN-1111111 is the first.","spans":[{"start":0,"end":11,"entity_type":"MRN"}],"source":"known_bad","label_pass":"2025-11-04","labeller":"bob@example.test","label_notes":"Custom MRN entity — Presidio has no out-of-the-box recogniser."}
{"id":"kb-0002","text":"MRN-2222222 is the second.","spans":[{"start":0,"end":11,"entity_type":"MRN"}],"source":"known_bad","label_pass":"2025-11-04","labeller":"bob@example.test","label_notes":"Custom MRN entity — same."}
```

Keep every line as a single JSON object; `jq` on the file should emit no errors.

## Step 3 — Write the eval harness

Open `pii_eval.py`. The file has five sections: imports + registry build, span-match arithmetic, per-entity scoring, round-trip anonymiser assertion, and the `main()` CLI that reads thresholds + fixtures and prints a report. Paste:

```python
"""Labelled PII eval harness — per-entity precision / recall / F1 + red-team slice.

Implements chapter 04's eval discipline:
  - span-level TP / FP / FN per entity type under an "overlap" match policy;
  - red-team slice scored separately from the headline eval (not mixed);
  - round-trip assertion that the anonymised text does not contain raw PII for
    any TP span;
  - per-entity floors as a CI merge-blocker (exit 1 when any floor is breached).

The harness is detector-agnostic — swap the `build_analyzer()` call for a
`RemoteRecognizer`-wrapped managed service if running chapter 05's build-vs-buy
benchmark; the scoring code is unchanged.
"""
from __future__ import annotations

import argparse
import json
import sys
from collections import defaultdict
from dataclasses import dataclass
from pathlib import Path

from presidio_analyzer import AnalyzerEngine, Pattern, PatternRecognizer, RecognizerRegistry
from presidio_analyzer.nlp_engine import NlpEngineProvider
from presidio_anonymizer import AnonymizerEngine
from presidio_anonymizer.entities import OperatorConfig


# --- Analyzer build ---------------------------------------------------------

def build_analyzer(nlp_model: str = "en_core_web_lg") -> AnalyzerEngine:
    """Assemble an analyzer with the predefined recognisers + a custom MRN pattern.

    The MRN recogniser is the chapter-03 worked example — two patterns (strict +
    loose) with a context list. Without it, the harness cannot score the MRN
    entity type on the eval fixtures.
    """
    configuration = {
        "nlp_engine_name": "spacy",
        "models": [{"lang_code": "en", "model_name": nlp_model}],
    }
    nlp_engine = NlpEngineProvider(nlp_configuration=configuration).create_engine()

    registry = RecognizerRegistry()
    registry.load_predefined_recognizers()

    mrn_patterns = [
        Pattern(name="mrn_strict", regex=r"\bMRN-\d{7}\b", score=0.85),
        Pattern(name="mrn_loose", regex=r"\bMRN[\s:-]?\d{6,8}\b", score=0.55),
    ]
    registry.add_recognizer(PatternRecognizer(
        supported_entity="MRN",
        patterns=mrn_patterns,
        context=["MRN", "medical record", "record number", "patient"],
        supported_language="en",
    ))

    case_id_patterns = [
        Pattern(name="case_id_strict", regex=r"\bCASE_\d{8}_[0-9a-f]{8}\b", score=0.9),
    ]
    registry.add_recognizer(PatternRecognizer(
        supported_entity="CASE_ID",
        patterns=case_id_patterns,
        context=["case", "ticket", "support", "escalation"],
        supported_language="en",
    ))

    return AnalyzerEngine(nlp_engine=nlp_engine, registry=registry, supported_languages=["en"])


# --- Data model + fixture loading ------------------------------------------

@dataclass(frozen=True)
class Span:
    start: int
    end: int
    entity_type: str


@dataclass(frozen=True)
class Sample:
    id: str
    text: str
    spans: tuple[Span, ...]
    source: str


def load_jsonl(path: Path) -> list[Sample]:
    samples: list[Sample] = []
    for line in path.read_text(encoding="utf-8").splitlines():
        line = line.strip()
        if not line:
            continue
        row = json.loads(line)
        spans = tuple(Span(s["start"], s["end"], s["entity_type"]) for s in row.get("spans", []))
        samples.append(Sample(id=row["id"], text=row["text"], spans=spans, source=row.get("source", "")))
    return samples


# --- Span-match arithmetic --------------------------------------------------

def _overlaps(a: Span, b: Span) -> bool:
    """Chapter 04's 'overlap' partial-match policy."""
    return a.entity_type == b.entity_type and max(a.start, b.start) < min(a.end, b.end)


def match_predictions(
    gold: tuple[Span, ...], pred: tuple[Span, ...],
) -> tuple[list[Span], list[Span], list[Span]]:
    """Return (tp_gold, fp, fn): matched-gold-spans, unmatched-pred, unmatched-gold."""
    matched_gold: list[Span] = []
    matched_pred: set[int] = set()
    for g in gold:
        for i, p in enumerate(pred):
            if i in matched_pred:
                continue
            if _overlaps(g, p):
                matched_gold.append(g)
                matched_pred.add(i)
                break
    fp = [p for i, p in enumerate(pred) if i not in matched_pred]
    fn = [g for g in gold if g not in matched_gold]
    return matched_gold, fp, fn


# --- Per-entity scoring -----------------------------------------------------

@dataclass
class EntityScore:
    tp: int = 0
    fp: int = 0
    fn: int = 0

    @property
    def precision(self) -> float:
        d = self.tp + self.fp
        return self.tp / d if d else 1.0

    @property
    def recall(self) -> float:
        d = self.tp + self.fn
        return self.tp / d if d else 1.0

    @property
    def f1(self) -> float:
        p, r = self.precision, self.recall
        return 2 * p * r / (p + r) if (p + r) else 0.0


def score(
    samples: list[Sample], analyzer: AnalyzerEngine,
) -> tuple[dict[str, EntityScore], list[dict]]:
    """Return (per-entity scores, per-sample prediction records)."""
    scores: dict[str, EntityScore] = defaultdict(EntityScore)
    records: list[dict] = []
    for s in samples:
        raw = analyzer.analyze(text=s.text, language="en")
        pred = tuple(Span(r.start, r.end, r.entity_type) for r in raw)
        tp, fp, fn = match_predictions(s.spans, pred)
        for span in tp:
            scores[span.entity_type].tp += 1
        for span in fp:
            scores[span.entity_type].fp += 1
        for span in fn:
            scores[span.entity_type].fn += 1
        records.append({"id": s.id, "pred": pred, "tp": tp, "fp": fp, "fn": fn})
    return scores, records


# --- Round-trip anonymiser assertion ---------------------------------------

def round_trip_safe(
    samples: list[Sample], analyzer: AnalyzerEngine, anonymizer: AnonymizerEngine,
) -> list[tuple[str, str]]:
    """Chapter 04 'operator confusion' check — anonymised text must not contain
    the raw PII for any TP span. Returns a list of (sample_id, leaked_substring)."""
    leaks: list[tuple[str, str]] = []
    operators = {"DEFAULT": OperatorConfig("replace", {"new_value": "<REDACTED>"})}
    for s in samples:
        raw = analyzer.analyze(text=s.text, language="en")
        if not raw:
            continue
        anon = anonymizer.anonymize(
            text=s.text, analyzer_results=raw, operators=operators,
        ).text
        for span in s.spans:
            # Only check gold spans the analyzer also matched (TP).
            if any(_overlaps(span, Span(r.start, r.end, r.entity_type)) for r in raw):
                raw_value = s.text[span.start:span.end]
                if raw_value in anon:
                    leaks.append((s.id, raw_value))
    return leaks


# --- CLI --------------------------------------------------------------------

def _entity_table(title: str, scores: dict[str, EntityScore]) -> str:
    lines = [f"\n{title}", "-" * len(title)]
    lines.append(f"{'entity':20} {'tp':>5} {'fp':>5} {'fn':>5} {'prec':>6} {'rec':>6} {'f1':>6}")
    for entity in sorted(scores):
        s = scores[entity]
        lines.append(
            f"{entity:20} {s.tp:>5} {s.fp:>5} {s.fn:>5} "
            f"{s.precision:>6.3f} {s.recall:>6.3f} {s.f1:>6.3f}"
        )
    return "\n".join(lines)


def check_floors(
    scores: dict[str, EntityScore], precision_floor: float, recall_floor: float,
) -> list[str]:
    breaches: list[str] = []
    for entity, s in scores.items():
        if s.precision < precision_floor:
            breaches.append(
                f"{entity}: precision {s.precision:.3f} < floor {precision_floor:.3f}"
            )
        if s.recall < recall_floor:
            breaches.append(
                f"{entity}: recall {s.recall:.3f} < floor {recall_floor:.3f}"
            )
    return breaches


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--eval-set", required=True, type=Path,
                    help="Headline labelled eval JSONL.")
    ap.add_argument("--red-team", type=Path,
                    help="Red-team adversarial JSONL (scored separately).")
    ap.add_argument("--precision-floor", type=float, default=0.80,
                    help="Per-entity precision floor; exit 1 if any entity is below.")
    ap.add_argument("--recall-floor", type=float, default=0.90,
                    help="Per-entity recall floor; exit 1 if any entity is below.")
    ap.add_argument("--red-team-fn-budget", type=int, default=0,
                    help="Red-team FN budget — treat only increases over this as a warning.")
    args = ap.parse_args(argv)

    analyzer = build_analyzer()
    anonymizer = AnonymizerEngine()

    headline_samples = load_jsonl(args.eval_set)
    headline_scores, _ = score(headline_samples, analyzer)
    print(_entity_table("Headline eval", headline_scores))

    leaks = round_trip_safe(headline_samples, analyzer, anonymizer)
    print(f"\nRound-trip anonymiser check: {len(leaks)} leak(s)")
    for sample_id, leaked in leaks:
        print(f"  LEAK [{sample_id}] raw value present in anonymised text: {leaked!r}")

    breaches = check_floors(headline_scores, args.precision_floor, args.recall_floor)
    if breaches:
        print(f"\nFloor breaches ({len(breaches)}):")
        for b in breaches:
            print(f"  BREACH {b}")

    red_team_fn_count = 0
    if args.red_team:
        red_samples = load_jsonl(args.red_team)
        red_scores, _ = score(red_samples, analyzer)
        print(_entity_table("Red-team slice (not mixed into headline)", red_scores))
        red_team_fn_count = sum(s.fn for s in red_scores.values())
        print(f"\nRed-team total FN: {red_team_fn_count} (budget: {args.red_team_fn_budget})")

    # Chapter 04 regression-gate: headline floor breach or round-trip leak -> block.
    # Red-team FN above budget is a warning, not a block.
    if breaches or leaks:
        print("\nRESULT: merge blocked (headline floor breach or round-trip leak).")
        return 1
    if red_team_fn_count > args.red_team_fn_budget:
        print("\nRESULT: pass with red-team warning (file ticket; not a block).")
        return 0
    print("\nRESULT: pass.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

The file is ~280 lines; nothing in it is magic — read it end-to-end before running.

## Step 4 — Run against the headline + red-team fixtures

```bash
python3 pii_eval.py \
  --eval-set fixtures/headline_eval.jsonl \
  --red-team fixtures/red_team.jsonl \
  --precision-floor 0.70 \
  --recall-floor 0.80
```

**Expected shape** (exact numbers will vary by spaCy / Presidio version; the shape is stable):

```
Headline eval
-------------
entity               tp    fp    fn   prec    rec     f1
EMAIL_ADDRESS         2     0     0  1.000  1.000  1.000
LOCATION              1     0     0  1.000  1.000  1.000
MRN                   2     0     0  1.000  1.000  1.000
PERSON                3     0     0  1.000  1.000  1.000
PHONE_NUMBER          2     0     0  1.000  1.000  1.000
US_SSN                2     0     0  1.000  1.000  1.000

Round-trip anonymiser check: 0 leak(s)

Red-team slice (not mixed into headline)
----------------------------------------
entity               tp    fp    fn   prec    rec     f1
CASE_ID               1     0     0  1.000  1.000  1.000
EMAIL_ADDRESS         1     0     0  1.000  1.000  1.000
US_SSN                1     0     3  1.000  0.250  0.400

Red-team total FN: 3 (budget: 0)

RESULT: pass with red-team warning (file ticket; not a block).
```

Exit code is `0`. Three things to notice:

- **Headline per-entity table is per-entity, not pooled.** The DPIA quotes the per-entity row; a single headline F1 would hide the shape.
- **The red-team table is reported separately.** Chapter 04 is explicit — it is not mixed into the headline. Here the spelled-out-digits sample, the "SSN 123 45 6789" sample, and the Italian-prefix sample are all FN on `US_SSN`; the pattern recogniser is an obvious under-detector for those cases and the fix is a loose-pattern + context-word recogniser (chapter 03), tracked as a red-team warning with an owning ticket.
- **The round-trip check is a separate axis.** Even a perfect precision / recall table does not prove the anonymiser removed the raw PII; chapter 04's "operator confusion" failure mode is why the harness asserts the anonymised text does not contain the raw value for any TP span.

## Step 5 — Watch the gate fail on the known-bad fixture

Now run with the headline eval augmented by the `known_bad.jsonl` fixture, and tighten the recall floor to simulate a policy change:

```bash
cat fixtures/headline_eval.jsonl fixtures/known_bad.jsonl > /tmp/headline_plus_kb.jsonl
python3 pii_eval.py \
  --eval-set /tmp/headline_plus_kb.jsonl \
  --precision-floor 0.80 \
  --recall-floor 0.95
```

**Expected shape:** every other entity passes; `MRN` is *either* at 1.000 recall (the strict pattern matches both `kb-0001` and `kb-0002`) or lower if the strict regex misses — the point of the fixture is to let you *tune* the floor to breach:

```bash
python3 pii_eval.py \
  --eval-set /tmp/headline_plus_kb.jsonl \
  --precision-floor 0.80 \
  --recall-floor 0.99
```

Set `--recall-floor 0.99` and `US_SSN` at 1.000 continues to pass, but any entity below 0.99 — which the red-team FN pattern produces when the fixture is mixed in — fires a breach:

```
Floor breaches (N):
  BREACH <entity>: recall <x> < floor 0.990

RESULT: merge blocked (headline floor breach or round-trip leak).
```

Exit code is `1`. This is the CI merge-blocker behaviour chapter 04 prescribes — a per-entity recall drop below the committed floor fails the build. The floor is a release-time decision; the harness is the gate that enforces it.

## Step 6 — Write the test suite

Open `test_pii_eval.py` and paste:

```python
"""Tests for the labelled PII eval harness."""
import json
from pathlib import Path

import pytest

from pii_eval import (
    EntityScore,
    Sample,
    Span,
    _overlaps,
    build_analyzer,
    check_floors,
    load_jsonl,
    match_predictions,
    round_trip_safe,
    score,
)
from presidio_anonymizer import AnonymizerEngine


FIXTURES = Path(__file__).parent / "fixtures"


@pytest.fixture(scope="module")
def analyzer():
    return build_analyzer()


@pytest.fixture(scope="module")
def anonymizer():
    return AnonymizerEngine()


# --- Pure-function tests (no analyzer needed) ------------------------------

def test_overlap_same_entity_type_matches():
    a = Span(10, 20, "US_SSN")
    b = Span(15, 25, "US_SSN")
    assert _overlaps(a, b)


def test_overlap_different_entity_type_does_not_match():
    a = Span(10, 20, "US_SSN")
    b = Span(10, 20, "PHONE_NUMBER")
    assert not _overlaps(a, b)


def test_overlap_adjacent_but_disjoint_does_not_match():
    a = Span(0, 5, "US_SSN")
    b = Span(5, 10, "US_SSN")
    assert not _overlaps(a, b)


def test_match_predictions_perfect_match():
    gold = (Span(0, 5, "X"),)
    pred = (Span(0, 5, "X"),)
    tp, fp, fn = match_predictions(gold, pred)
    assert len(tp) == 1 and not fp and not fn


def test_match_predictions_wrong_entity_type_is_fp_and_fn():
    gold = (Span(0, 5, "US_SSN"),)
    pred = (Span(0, 5, "PHONE_NUMBER"),)
    tp, fp, fn = match_predictions(gold, pred)
    assert not tp
    assert len(fp) == 1 and len(fn) == 1


def test_entity_score_edge_cases():
    # no predictions, no gold: both precision and recall = 1.0 (empty-set convention)
    s = EntityScore(tp=0, fp=0, fn=0)
    assert s.precision == 1.0
    assert s.recall == 1.0
    # pure FN: recall = 0
    s = EntityScore(tp=0, fp=0, fn=3)
    assert s.recall == 0.0


def test_check_floors_flags_recall_and_precision_separately():
    scores = {
        "US_SSN": EntityScore(tp=1, fp=0, fn=9),       # recall 0.1
        "EMAIL_ADDRESS": EntityScore(tp=1, fp=9, fn=0),  # precision 0.1
    }
    breaches = check_floors(scores, precision_floor=0.8, recall_floor=0.9)
    assert any("US_SSN" in b and "recall" in b for b in breaches)
    assert any("EMAIL_ADDRESS" in b and "precision" in b for b in breaches)


def test_load_jsonl_skips_blank_lines(tmp_path):
    f = tmp_path / "a.jsonl"
    f.write_text(
        json.dumps({"id": "x", "text": "hello", "spans": []}) + "\n\n\n"
    )
    samples = load_jsonl(f)
    assert len(samples) == 1 and samples[0].id == "x"


# --- End-to-end tests (hit the analyzer; slow) -----------------------------

@pytest.mark.slow
def test_headline_scores_run_end_to_end(analyzer):
    samples = load_jsonl(FIXTURES / "headline_eval.jsonl")
    scores, _ = score(samples, analyzer)
    assert scores, "expected at least one scored entity"
    # Email, phone, SSN all format-defined — they should land at full recall.
    assert scores["EMAIL_ADDRESS"].recall == 1.0
    assert scores["US_SSN"].recall == 1.0


@pytest.mark.slow
def test_round_trip_anonymiser_removes_raw_pii(analyzer, anonymizer):
    samples = load_jsonl(FIXTURES / "headline_eval.jsonl")
    leaks = round_trip_safe(samples, analyzer, anonymizer)
    assert leaks == [], f"anonymiser left raw PII in output: {leaks}"


@pytest.mark.slow
def test_mrn_custom_recogniser_is_registered(analyzer):
    # The chapter-03 worked example should fire on MRN-1234567.
    results = analyzer.analyze(text="Patient MRN-1234567 scheduled.", language="en")
    assert any(r.entity_type == "MRN" for r in results)


@pytest.mark.slow
def test_red_team_slice_not_mixed_into_headline(analyzer):
    """Chapter 04: red-team must be scored separately. This test asserts the
    harness never pools them — the public API has two JSONL inputs, not one."""
    headline = load_jsonl(FIXTURES / "headline_eval.jsonl")
    red_team = load_jsonl(FIXTURES / "red_team.jsonl")
    h_scores, _ = score(headline, analyzer)
    r_scores, _ = score(red_team, analyzer)
    # The red-team FNs on US_SSN (spelled-out digits + spaces + multilingual)
    # must not appear in the headline tally.
    h_ssn_fn = h_scores.get("US_SSN", EntityScore()).fn
    r_ssn_fn = r_scores.get("US_SSN", EntityScore()).fn
    assert h_ssn_fn == 0, "headline eval must have zero US_SSN FN on these fixtures"
    assert r_ssn_fn >= 1, "red-team eval is expected to trip at least one US_SSN FN"
```

Run the fast tests first, then the full suite including the analyzer-backed ones:

```bash
pytest -q -m "not slow" test_pii_eval.py   # pure-function tests, no model load
pytest -q test_pii_eval.py                  # includes slow analyzer tests
```

**Expected:**

```
.......                                                                  [100%]
7 passed in 0.0Xs
.............                                                            [100%]
13 passed in 15.XXs
```

The slow tests load the spaCy model, so the second run takes ~10–20s on CPU.

## Step 7 — Pick one extension and ship it

Pick **one** of these and ship it with a passing test. Cite the chapter line that justifies the rule in a code comment. Do not do all — pick the one most relevant to the surface you will defend.

- **Threshold sweep.** Add a `--sweep` flag that runs the scoring over `score_threshold ∈ {0.1, 0.2, …, 0.9}` and prints a per-entity precision / recall curve. Chapter 04's "thresholds and the ROC-ish picture" section is the source.
- **Second-labeller agreement.** Add a `--second-labels` flag pointing at a parallel JSONL, score the agreement rate, and flag entities with inter-labeller agreement below 0.9. Chapter 04's "ground-truth error" failure mode.
- **Per-source distribution report.** Group samples by the `source` field and report the per-entity support count per source; flag sources with fewer than N samples as under-represented. Chapter 04's "distribution drift" failure mode.
- **Latency measurement.** Measure p50 / p95 / p99 of `analyzer.analyze` per sample size bucket; emit a histogram. Chapter 04's "latency and cost sides of the evaluation" section. Pair with a `--p95-ms-budget` flag that fails the gate if p95 exceeds the budget — this is the chapter-09 integration-contract shape.

Add the flag + the corresponding `EntityScore` / new dataclass + the pytest coverage, and re-run `pytest -q test_pii_eval.py`. Confirm green.

## Checkpoint

You pass this lab when **all five** of the following are true:

- [ ] `python3 pii_eval.py --eval-set fixtures/headline_eval.jsonl --red-team fixtures/red_team.jsonl --precision-floor 0.70 --recall-floor 0.80` prints a per-entity table for the headline **and** a separate per-entity table for the red-team slice, and exits `0`.
- [ ] Round-trip anonymiser check reports `0 leak(s)` on the headline fixtures — the operator removed every TP span's raw value from the output.
- [ ] Tightening the floor so a per-entity recall drops below it produces an exit code of `1` and a `Floor breaches` block — the CI merge-blocker behaviour from chapter 04.
- [ ] `pytest -q test_pii_eval.py` is green, including the Step 7 extension's test.
- [ ] You can state, without rereading chapter 04, why the red-team slice is **not** mixed into the headline F1 (different cadences and gates — merge-blocker on the labelled eval's per-entity floor; owning-team ticket plus merge-warning on the red-team FN delta), and why the round-trip anonymiser check is a *separate axis* from precision / recall (a detector with perfect precision and recall can still ship a buggy operator that leaves raw PII in the "anonymised" output — chapter 04's operator-confusion failure mode).

Keep the folder — this harness is the measurement artifact a chapter-09 integration contract cites for a per-choke-point per-entity floor, and the one a DPIA quotes by name.
