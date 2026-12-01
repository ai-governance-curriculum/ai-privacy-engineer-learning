# Quiz 01 — PII / PHI / PCI Detection, Classification, and Redaction Pipelines at Production Scale

**Scope:** every chapter of mod-104 (01–10). Twelve multiple-choice questions, each with one best answer. Pick the option that best reflects what the chapters actually teach — not the option that merely sounds correct in general privacy practice. Chapters 04, 05, 07, and 09–10 (one combined question that spans the integration contract and the peer-role boundary) each get two questions; chapters 01, 02, 03, 06, and 08 each get one — reflecting how heavily each chapter carries measurement, build-vs-buy, and de-identification mathematics.

An answer key with per-question explanations is at the bottom; do not scroll until you have committed to an answer for every question.

---

## Q1 — The five choke-points and their different FP / FN profiles

A platform engineer argues that because "redaction is redaction", the same detector configuration (same engine, same threshold, same operator) can be reused at every choke-point in the AI data path. Based on chapter 01's "five choke-points" framing, which option best matches the chapter?

- **A.** Correct — a single global PII configuration simplifies operations and is what the chapter recommends.
- **B.** Wrong. Chapter 01 names five choke-points (ingest / retrieval / prompt / completion / output) and is explicit that each has a different *FP cost*, a different *FN cost*, a different *latency budget*, and a different *failure mode*. Ingest tolerates FP because the training sentence loses specificity but tolerates no FN because the model memorises what it sees; the output side flips both — a redacted name the user owns ruins the product, while a missed name belonging to another tenant is a cross-tenant breach. The detector is shared, but the operator, the threshold, and the budget are per-choke-point.
- **C.** Wrong, but only because different jurisdictions need different configurations — within one jurisdiction one configuration is fine.
- **D.** Correct for standard entities; only custom entities need per-choke-point tuning.

## Q2 — Why the analyzer's single `score_threshold` is a coarse knob

A new engineer proposes setting `AnalyzerEngine.default_score_threshold = 0.5` globally and then reporting one headline F1 to the DPIA. Based on chapter 02's "`score`, `score_threshold`, and calibrated confidence" section, which option matches the chapter?

- **A.** Correct — a single global threshold is the chapter's recommended production configuration.
- **B.** Correct — Presidio's scores are calibrated probabilities across recognisers, so a single global threshold is well-defined.
- **C.** Wrong. Chapter 02 is explicit that Presidio's scores "are *not* calibrated probabilities across recognisers" — a pattern-only US_SSN emits 0.5, a checksum-valid match emits 0.85, a context-enhanced bump adds another ~0.15, and different recognisers use different internal scales. A single global threshold is "a coarse knob"; tune per-entity by post-filtering or by setting a per-recogniser `default_score_threshold`, and use scores for ordering and overlap resolution, not as release-gate probabilities. The headline F1 is also wrong on its own; chapter 04 requires the per-entity table.
- **D.** Wrong, but only because `0.5` is too low — the correct global threshold is `0.8`.

## Q3 — When to pick a `PatternRecognizer` vs. fine-tuned NER vs. `RemoteRecognizer`

A product team has three new domain entities to detect: a hospital's MRN with a fixed `MRN-\d{7}` format and a Luhn-like checksum; a drug brand name mentioned in free prose; and a biomarker-ID whose detector is owned by a sister platform team and lives behind an internal service. Based on chapter 03's "four shapes of a custom recogniser" section, which option matches?

- **A.** All three should be `PatternRecognizer` — regex is the fastest path and covers everything.
- **B.** All three should be fine-tuned NER models — pattern-based recognisers are deprecated in current Presidio releases.
- **C.** MRN → `PatternRecognizer` with a `validate_result` checksum override (format is stable and checksum-verifiable); drug brand name → NER-fine-tuned (not pattern-identifiable in free prose); biomarker-ID → `RemoteRecognizer` wrapping the sister team's service (organisational boundary + specialist detector). Chapter 03 is explicit: use pattern where the entity is parseable, fine-tune NER where it is not, and remote where organisational boundaries make it right. The chapter also warns that remote recognisers add a network hop to the latency budget, so they belong off the prompt-side path by default.
- **D.** MRN → `RemoteRecognizer`; drug brand name → `PatternRecognizer`; biomarker-ID → fine-tuned NER. Pattern coverage is reserved for free prose.

## Q4 — Reversibility classes of anonymisation operators

A design review proposes using `encrypt` with a KMS-held key on prompt / completion log sinks "so investigators can still read logs under break-glass authorisation", and labels the resulting sink "redacted". Based on chapter 04's operator table and reversibility-class discussion, which option matches?

- **A.** Correct — `encrypt` is the only operator that preserves the raw value, and labelling the sink "redacted" is accurate because the plaintext is not stored in cleartext.
- **B.** The operator is fine but the label is misleading. Chapter 04 defines three reversibility classes — *irreversible* (`redact`, `mask`, `replace` with non-unique replacement), *irreversible-but-stable* (`hash`, counter-backed `replace`), and *reversible under key* (`encrypt`, `custom` vault-tokenise). A log sink labelled "redacted" that is actually "encrypted under a key the vendor or investigator holds" is the named failure mode the reversibility-class tagging exists to prevent. Chapter 04's choke-point table also recommends *irreversible* operators on the log side specifically because the log is retained and a reversible operator means the key-holder / vault holds the raw for the life of the log; prefer `hash` or `replace` for completion-log sinks.
- **C.** Correct, because `encrypt` is irreversible — only `hash` is reversible.
- **D.** Wrong, but only because the key should be held by the application, not by a KMS.

## Q5 — What counts as a valid labelled eval for a PII detector

A teammate produces a labelled eval set by taking 2,000 documents from the same training-corpus snapshot the custom recognisers were tuned on, running the current analyzer over them, and labelling only the spans the analyzer returned (confirming each as TP or discarding as FP). Based on chapter 04's labelled-eval + common-failure-modes discussion, which option matches?

- **A.** The approach is sound — labelling only the analyzer's returned spans is efficient and produces a usable eval set.
- **B.** The approach has two failures chapter 04 calls out by name. First, drawing the eval from the corpus the detector was tuned on is **label leakage** — "measurements are optimistic. Keep a held-out eval that the tuning loop never sees". Second, labelling only the returned spans means **FN can never be measured** — a real PII span the analyzer missed is invisible to the eval. The chapter requires the labeller to work through the raw text, mark every span independently, and then diff against the detector's output. The chapter also prescribes a 10% second-labeller rotation to catch ground-truth error.
- **C.** The approach is sound for precision measurement but should be supplemented with a separate manual pass for recall — which is what the teammate should do next.
- **D.** The approach is wrong only because the eval set is too small; 10,000 documents is the chapter's minimum.

## Q6 — Entity-mapping as a build-vs-buy artifact in its own right

A procurement team asks why the build-vs-buy benchmark includes a separately-authored entity-mapping YAML (US_SSN ↔ `US_SOCIAL_SECURITY_NUMBER` ↔ `SSN` ↔ `USSocialSecurityNumber` ↔ `SSN`; `IN_AADHAAR` ↔ `INDIA_AADHAAR_INDIVIDUAL` ↔ `null` ↔ `null` ↔ `AADHAAR`) rather than a direct side-by-side F1 table. Based on chapter 05's "Rule 2 — Match entity-type nomenclature" + the matrix discussion, which option matches?

- **A.** It is bookkeeping — the mapping is purely for scoring and carries no decision content.
- **B.** The mapping *is itself a build-vs-buy artifact*. Chapter 05 is explicit: "a vendor whose catalogue does not cover your core entities is a vendor you will build around anyway." Explicit `null` cells (AWS Comprehend / Azure Language with no native `IN_AADHAAR` at benchmark date) are visible coverage gaps that pre-empt an F1 benchmark; without the mapping the benchmark would silently score two different entity sets as if they were the same. The matrix then quantifies the gap on your eval traffic. The chapter frames this as *measurement before opinions*.
- **C.** It is required only when the procurement team's chosen vendor has been pre-selected; otherwise it is optional.
- **D.** It is useful only for text — image / audio benchmarks do not need an equivalent mapping.

## Q7 — The Shape A / B / C decision from the matrix

A product team running an EU-hosted health product with ingest volumes above 500M characters per day, tight prompt-side latency budgets, and a custom clinical-entity catalogue asks whether the module recommends Presidio-only, managed-only, or a hybrid. Based on chapter 05's Shape A / B / C discussion, which option best matches?

- **A.** Managed-only (Shape B) — hyperscaler DLP APIs are the industry default and chapter 05 recommends them for all AI pipelines.
- **B.** Presidio-only (Shape A) — self-hosting with Presidio avoids every trade-off chapter 05 lists.
- **C.** Hybrid (Shape C) is "the common real answer". The traffic shape points to Presidio for ingest (per-call managed pricing scales linearly; 500M chars/day at managed rates is prohibitive) and Presidio at prompt-side (tight latency budgets; the managed network hop blows a p95). Managed services are appropriate where their catalogue beats Presidio's — the long tail of languages, or specialist modalities (voice / documents). The matrix (not a vibe) is the defence; data-residency + vendor-lock-in constraints and custom-catalogue breadth push this product further toward Presidio than a US B2C product with English-only traffic.
- **D.** The chapter refuses to recommend; it treats build-vs-buy as a purely contractual question with no engineering content.

## Q8 — Face data, voice data, and the biometric-compliance layer

A product team wants to ship a Gaussian-blur face-redaction step over meeting-room photographs uploaded to a bug-reporting tool, and a transcript-only release pattern for call-centre audio (the redacted transcript is stored; the raw audio is discarded). Based on chapter 06's operator-by-threat-model discussion + "the compliance layer" section + the latency / cost discussion, which option matches?

- **A.** Both are wrong — Gaussian blur is reversible and transcript-only release destroys the audit trail.
- **B.** Both choices are *defensible* in chapter 06's framing, with named caveats. Gaussian blur with a large kernel is *irreversible under attacker budget* for casual recognition; it is weaker than a solid-colour box against targeted super-resolution / blur-inversion attacks, and the DPIA records the threat model behind the choice. Transcript-only release is the simplest and strictest operator for voiceprint PII — it sidesteps the voice-conversion / pitch-shift research surface entirely. Chapter 06 also lands the compliance layer: faces are biometric data under GDPR Art. 9 (special category), full-face photographs are a listed HIPAA Safe Harbor identifier, and BIPA / CUBI impose opt-in consent for biometric capture; the DPIA records the lawful basis and a per-demographic recall slice (NIST FRVT) because face-detector recall varies by demographic. Multimodal belongs at ingest / retrieval, not the prompt-side synchronous path, because GPU-RetinaFace adds ~100ms per 1080p frame.
- **C.** Both are wrong — blur must always be replaced with a solid colour box, and audio must be retained for discovery requirements.
- **D.** The blur choice is defensible but the transcript-only release violates BIPA regardless of consent.

## Q9 — k-anonymity is not differential privacy

A data engineer plans to publish the same k-anonymised cohort monthly over a year (12 overlapping releases of the same underlying patient population), citing "k = 5 so the re-identification risk is bounded". Based on chapter 07's "comparing the three" table + "composability caveat" discussion, which option matches?

- **A.** Correct — a k = 5 release composes to a k = 5 bound across any number of releases.
- **B.** Wrong. Chapter 07 is explicit on the composability row of the comparison table: k-anonymity, l-diversity, and t-closeness all score **No** on "composes under multiple releases" and **Weak** on "composes under auxiliary data" — the guarantees are *syntactic* and "the moment you release a second (overlapping) table, or an attacker joins your release with an auxiliary dataset, the formal guarantee degrades or breaks." The DPIA citation must include the composability caveat and a compensating mechanism (release-tracking register; re-identification canary; review cycle). The module reaches for differential privacy (mod-106) when multi-release privacy is the requirement; k-anon with ARX is the industry default because it is well-understood, tool-supported, and regulator-accepted — not because it is state-of-the-art privacy.
- **C.** Correct, provided the k is raised to 10+ across the year.
- **D.** Wrong, but only because the l-diversity constraint is missing; adding l = 3 would make the composition safe.

## Q10 — Attacker model, records-at-risk, and the DPIA

A reviewer asks what distinguishes a "defensible chosen k" from "we picked k = 5 because that's what we always pick". Based on chapter 07's "the defence — what the DPIA cites" section + ARX risk-analysis discussion, which option matches?

- **A.** "k = 5 is the de facto regulator-citeable minimum" is enough; chapter 07 does not require additional defence.
- **B.** The chosen k is defensible when the DPIA cites: a QI classification register with rationale per column; an explicit attacker model (prosecutor / journalist / marketer) with assumed auxiliary datasets and attack cost; the committed generalisation hierarchies; information-loss metrics (precision / AECS / task-specific); records-at-risk from ARX at the chosen attacker model; a residual-risk statement that names the scenarios ARX's model does not cover (insider access, etc.) with their compensating controls; and the composability caveat (chapter 07 warns k-anon does not compose under multiple releases or unbounded auxiliary data). "k = 5 because we always pick 5" is specifically the pattern the chapter's defence section is written against.
- **C.** Only the records-at-risk number is required; the attacker model is implicit.
- **D.** Only the attacker model is required; the records-at-risk number is for the next release's retrospective.

## Q11 — Where Safe Harbor stops being sufficient

A clinical-NLP team plans to Safe-Harbor its longitudinal clinical-notes corpus (multi-visit, rich free-text narrative, rare-disease cohort) and use it to fine-tune an LLM they will ship as a hosted service to other health systems. Based on chapter 08's "known Safe Harbor failures" + "when to go Expert Determination" + "AI-specific pitfalls" sections, which option matches?

- **A.** Correct — if the 18 identifiers are removed and the actual-knowledge review is signed, Safe Harbor is a complete answer for any downstream use.
- **B.** Wrong on at least four grounds chapter 08 names directly. (1) **Longitudinal data** — a sequence of visit-year + diagnosis + 3-digit-ZIP still re-identifies most individuals even after the 18 identifiers are stripped. (2) **Free-text narrative** carries quasi-identifiers (occupation, family status, unique conditions) the Safe Harbor checklist does not list; the actual-knowledge clause is the only backstop. (3) **Rare-disease cohorts** — a 50-patient-nationwide cohort is identifying by the diagnosis alone. (4) **Model memorisation** at training time (Carlini et al. extraction) and **fine-tune drift** on month-N user prompts mean the "de-identification" claim at month 0 does not cover month 6's data path. The chapter's heuristic for this exact shape — longitudinal + rich free-text + ML training + external sharing — is Expert Determination, composed with DP (mod-106) for the release-time model artifacts, a memorisation audit (mod-105), and per-query retrieval ACL (mod-109).
- **C.** Wrong, but only because the "year of birth for ages >89" rule is missing from the checklist — add the top-code and Safe Harbor is sufficient.
- **D.** Wrong, but only because Safe Harbor requires a written expert attestation that the team did not obtain.

## Q12 — Chapter 09's integration contract as the boundary with `ai-risk-engineer`

A product team has both an `ai-risk-engineer` (L25) and an `ai-privacy-engineer` (L30) on roster. The risk engineer offers to "take PII off your plate" — build their own Presidio configuration, run a separate labelled eval for the product's broader risk register, and author a one-row pipeline-wide integration summary for their DPIA section. Based on chapter 09's "choke-point contract — one row per integration" section and chapter 10's boundary / failure-mode discussion, which option matches?

- **A.** Accept — the risk engineer's broader coverage subsumes the privacy engineer's module, and two parallel detectors give the product defence in depth.
- **B.** Decline, and cite both chapters by content. Chapter 09 prescribes one integration contract row *per choke-point, per service* — location in the code path, engine + NLP + catalogue + language + entity-scope + score threshold, operator *per entity type*, latency budget with action-on-breach, measurement discipline (eval set + per-entity precision / recall floors + red-team gate), named owner, DPIA section — and closes with "If a choke-point does not have one, it is an uncontrolled integration"; a one-row pipeline-wide summary hides exactly the differences the chapter is written to surface (the log-side's irreversible-operator rule, the prompt-side's multi-turn / streaming / provider-prompt-cache failure modes, the ingest-side recall vs. output-side precision bias, the per-choke-point per-entity FN the release YAML measures separately). Chapter 10 names *duplication* as one of the two boundary failure modes: two sets of recognisers with different versions, two divergent evals, two contradictory procurement recommendations, and a documentation chain the regulator reads as inconsistent. The counter-pattern is one shared recogniser catalogue + one shared eval set + one DPIA citation — the risk engineer's mod-107 work *references* the privacy engineer's catalogue and eval, not a parallel one; the risk engineer may stand up the first wiring if availability requires it, but the privacy engineer inherits the configuration and eval ownership from first release. Chapter 10's second failure mode, *silent gap*, is prevented by the explicit ownership column in the chapter-09 integration contract so every choke-point and every artifact has exactly one name.
- **C.** Accept the eval work but reject the configuration — the risk engineer can score a parallel labelled set as long as the recogniser catalogue is shared.
- **D.** Decline on cost grounds alone — two detectors double the infrastructure spend.

---

## Answer key

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Chapter 01's five-choke-point enumeration gives each choke-point its own FP cost / FN cost / latency budget / recommended operator. Ingest's "FP moderate, FN very high" flips to output's "FP high, FN varies by whether the user owns the data"; chapter 01 closes the section with "The five choke-points are different problems. They share a detector but not an operator, not a latency budget, not a FP / FN target, and not a failure mode." Chapter 09 then lands the per-choke-point integration contract. |
| 2 | **C** | Chapter 02's "`score`, `score_threshold`, and calibrated confidence" section says the scores "are *not* calibrated probabilities across recognisers" — a pattern-only US_SSN emits 0.5, a checksum-valid match 0.85, context-boosted matches another ~0.15, and different recognisers use different internal scales. The chapter calls the single global threshold "a coarse knob" and prescribes per-entity tuning via post-filtering or `default_score_threshold`; chapter 04 reinforces by requiring the per-entity table in the eval YAML. |
| 3 | **C** | Chapter 03's "four shapes of a custom recogniser" section is explicit: pattern where parseable, NER-fine-tune where not, remote where organisational boundaries make it right. The chapter also shows the `validate_result` checksum pattern on a Luhn example, documents the latency / rate-limit / fail-closed discipline for `RemoteRecognizer`, and warns that network-hop stacking keeps remote recognisers off the prompt-side path by default. |
| 4 | **B** | Chapter 04's reversibility table names three classes — *irreversible*, *irreversible-but-stable*, *reversible under key* — and the chapter is explicit that "A log sink labelled 'redacted' that is actually 'encrypted' with a key the vendor holds is a known failure mode." Chapter 04's choke-point table also recommends `hash` or `replace` (not `encrypt`) at the completion-log side because the log is retained and a reversible operator means the key-holder holds the raw for the life of the log. "Every operator configuration in a pipeline must have its reversibility class documented." |
| 5 | **B** | Chapter 04's "common failure modes in the eval" calls out both patterns by name — "Label leakage: the eval set is drawn from the same corpus the detector was tuned on. Measurements are optimistic. Keep a held-out eval that the tuning loop never sees" — and the labelled-eval schema is a full-text labelling pass against the raw document, not a confirm-what-the-analyzer-returned pass (which can never measure FN). The chapter also prescribes a 10% second-labeller rotation to catch ground-truth error. |
| 6 | **B** | Chapter 05's "Rule 2 — Match entity-type nomenclature" section says "The mapping is itself a build-vs-buy artifact — a vendor whose catalogue does not cover your core entities is a vendor you will build around anyway." Explicit `null` cells mark the visible coverage gaps that pre-empt an F1 benchmark; the matrix then measures what remains. The chapter's framing throughout is measurement before opinions. |
| 7 | **C** | Chapter 05's "Shape C — Hybrid" paragraph says the hybrid is "the common real answer" and lists the patterns: "Presidio for ingest + retrieval; managed for prompt / completion" (where volume-based pricing bites and latency budgets are tight respectively), "Presidio for English; managed for the long tail of languages", and "Presidio for standard entities; a specialist vendor for domain-specific". The 500M-chars/day + tight-p95 + EU-residency + custom-clinical-catalogue combination sits squarely in the Shape C territory the chapter describes; the matrix itself is the defence. |
| 8 | **B** | Chapter 06's face-operator discussion labels Gaussian blur "irreversible under attacker budget" (ineffective against super-resolution / blur-inversion in the targeted-attack case) and recommends solid-boxing for high-threat-model surfaces; the choice is a DPIA-recorded threat-model decision. The audio section names transcript-only release as "the simplest and strictest" voiceprint operator. The compliance-layer section places faces and voiceprints under GDPR Art. 9 special-category, cites the HIPAA Safe Harbor full-face-photograph identifier, BIPA / CUBI opt-in requirements, and the EU AI Act's biometric-categorisation posture; the per-demographic recall slice (NIST FRVT) is the bias-aware eval requirement. Chapter 06's latency section places multimodal at ingest / retrieval rather than the synchronous prompt-side path because GPU-RetinaFace adds ~100ms per 1080p frame. |
| 9 | **B** | Chapter 07's comparison table scores k-anonymity (and l-diversity and t-closeness) **No** on "composes under multiple releases" and **Weak** on "composes under auxiliary data", and the chapter's text says "the moment you release a second (overlapping) table, or an attacker joins your release with an auxiliary dataset, the formal guarantee degrades or breaks." "Treating k-anon as DP" is called out in the chapter's "common mistakes" list as the classic failure, and DP (mod-106) is cited as the strong answer when multi-release privacy is the requirement. |
| 10 | **B** | Chapter 07's "the defence — what the DPIA cites" section enumerates exactly this list: QI classification register with rationale; attacker model (prosecutor / journalist / marketer) with auxiliary assumed and attack cost; generalisation hierarchies; information-loss metrics; records-at-risk from ARX; residual-risk statement with compensating controls; composability caveat. The chapter's "common mistakes" list includes picking a k without the defence as a failure mode in itself; "k = 5 because we always pick 5" is the explicit anti-pattern. |
| 11 | **B** | Chapter 08's "known Safe Harbor failures" section names longitudinal data, free-text narrative QIs, external linkage (Narayanan / Shmatikov), imaging / audio detector residual FN, and rare conditions as the five failure modes; "AI-specific pitfalls" adds model memorisation (Carlini et al.), fine-tune drift, RAG retrieval exposure, prompt / completion logs, and cross-release linkage. The chapter's heuristic is: longitudinal + rich free-text + ML training + external sharing → Expert Determination, and the ML-training layer composes additionally with DP (mod-106) for release-time model artifacts, memorisation audit (mod-105), and retrieval ACL (mod-109). |
| 12 | **B** | Chapter 09's "choke-point contract — one row per integration" section prescribes the exact row shape (location, detector, operator per entity type, latency budget + action-on-breach, measurement with per-entity floors + red-team gate, owner, DPIA section) and closes with "If a choke-point does not have one, it is an uncontrolled integration". Chapter 10's boundary section names *duplication* (failure mode A: two parallel configurations, two divergent evals, inconsistent documentation chain for the regulator) and *silent gap* (failure mode B: neither role covering multimodal / tabular / HIPAA) as the two team-level failures the boundary contract prevents; the counter-pattern is one shared recogniser catalogue, one shared eval set, one DPIA citation, with the peer's mod-107 work *referencing* the privacy engineer's catalogue and eval rather than running a parallel one. Chapter 10's review-sentence paragraph is the privacy engineer owning design (configuration + catalogue + build-vs-buy + multimodal + de-identification method + integration contract) while the peer runs a parallel eval against the *shared* labelled set as part of their broader risk register. |

## Chapter coverage

| Chapter | Question(s) |
|---------|-------------|
| 01 — Why PII detection is the AI data-path tax | Q1 |
| 02 — Presidio architecture and recognisers | Q2 |
| 03 — Custom recognisers | Q3 |
| 04 — Operators + eval harness | Q4, Q5 |
| 05 — Managed-service comparison | Q6, Q7 |
| 06 — Multimodal | Q8 |
| 07 — k-anon / l-div / t-closeness | Q9, Q10 |
| 08 — HIPAA Safe Harbor vs. Expert Determination | Q11 |
| 09 — Integrating into the AI data path | Q12 |
| 10 — Boundary to `ai-risk-engineer` | Q12 |
