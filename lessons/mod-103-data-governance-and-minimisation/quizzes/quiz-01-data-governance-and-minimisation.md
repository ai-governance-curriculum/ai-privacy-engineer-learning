# Quiz 01 — Data Governance and Minimisation for AI (Training, Retrieval, Inference)

**Scope:** every chapter of mod-103 (01–08). Twelve multiple-choice questions, each with one best answer. Pick the option that best reflects what the chapters actually teach — not the option that merely sounds correct in general privacy practice. Chapters 02–06 each get two questions; chapters 01, 07, and 08 each get one.

An answer key with per-question explanations is at the bottom; do not scroll until you have committed to an answer for every question.

---

## Q1 — The four controls this module delivers

A newly-arrived teammate asks what "mod-103 the privacy engineer owns" actually produces on top of the mod-102 threat-model bundle. Chapter 01 frames the answer as four controls each anchored to GDPR Art. 5. Which option best matches the chapter?

- **A.** One control: a DPIA. Everything else is mod-111's job.
- **B.** Four controls: documentation (datasheet + ML-BOM), propagation (consent / legal-basis tags that survive ETL and vectorisation), minimisation (collection / processing / retention / output), and substitution (vault + tokenisation and synthetic data). Each maps to an Art. 5 anchor: (a)+(2) for documentation, (b) for propagation, (c)+(e) for minimisation, (f) for vault + tokenisation.
- **C.** Three controls: PII detection (mod-104), differential privacy (mod-106), and unlearning (mod-110). mod-103 is the integration layer only.
- **D.** One control: a schema lint rule that rejects unlabelled columns. Everything else belongs to the security peer.

## Q2 — The residual-risk claim is load-bearing

A colleague's datasheet closes its §7 Maintenance section with "we have taken appropriate measures and no significant risk remains". Based on chapter 02's "residual-risk claim — write it like a paragraph, sign it" guidance, which option best captures the chapter's critique?

- **A.** The sentence is adequate — a boilerplate statement signals confidence and avoids inviting further questions from the auditor.
- **B.** The sentence fails the chapter's test. A defensible residual-risk paragraph names the *specific* residual scenarios, the *compensating control* for each, the *trigger* that would re-open the assessment, and the *accountable signatory* with a date. "Appropriate measures, no significant risk" is a failure to answer; specificity is what distinguishes a review artifact from a questionnaire.
- **C.** The residual-risk claim is optional; publishing the datasheet alone is enough.
- **D.** The claim should live in a wiki, not in the datasheet repo, so marketing can rewrite it without engineering review.

## Q3 — Retrieval-corpus datasheets differ from training-corpus datasheets

A product team asks whether their RAG retrieval corpus can share the training corpus's datasheet. Chapter 02's "datasheet for a *retrieval* corpus — what differs" section is explicit about why not. Which option best matches the chapter?

- **A.** Yes — if the same underlying records produced both, one datasheet covers both.
- **B.** No. A retrieval corpus datasheet records tenant scope, chunking scheme, freshness / replication lag, embedding-model name + version (the *embedding* is a derivative data store and not privacy-neutral per vec2text-style attacks), author-consent-to-index (authors often consent to publication but not vectorisation), and the right-to-be-forgotten path that names the re-indexing job. Share none of this, you do not have an auditable retrieval posture.
- **C.** No, but only because retrieval corpora never carry personal data.
- **D.** Yes — the retrieval corpus is "just an index", so no datasheet is required at all.

## Q4 — Granularity of the `purpose` tag

A product manager proposes `purpose: "service_improvement"` as the propagation tag for records consumed by *any* ML training or retrieval index at the company "to keep things simple". Based on chapter 03's "granularity trap — purpose is specific or it is useless" section, which option matches?

- **A.** Correct — a single broad `purpose` reduces schema complexity and is what regulators expect.
- **B.** Wrong. Art. 6(1)(a) consent must be *specific* (EDPB Opinion 28/2024 and the ICO AI guidance are explicit). `fine_tune_support_assistant_v3` is auditable and revokable; `service_improvement` is not. Where product wants broader coverage, the engineering answer is a *more granular consent with pre-authorised purpose expansion* ("we will tell you when we propose adding a purpose"), not a looser tag.
- **C.** Correct — propagation tags do not need to be specific because the datasheet summarises purpose at the dataset level.
- **D.** Wrong, but only for consent-basis records; for legitimate-interests records a broad purpose is fine.

## Q5 — What the job-manifest matcher should do with an untagged record

A training-pipeline engineer asks what the matcher should do when a candidate record carries no `lawful_basis` field at all — not an unknown enum value, but a missing field. Based on chapter 03's "downstream job matcher — the invariant you enforce" section, which option matches?

- **A.** `include` — absence of basis means the record is unencumbered.
- **B.** `exclude` — the record is rejected but may be valid for another job.
- **C.** `hard-fail` — a record carrying no basis fields at all is a *bug*, not a data-rejection event; the matcher pages the data-platform owner rather than silently dropping the row.
- **D.** `include-with-default` — assign the legitimate-interests basis as a default so the pipeline keeps running.

## Q6 — Why collapsing "minimise" into one obligation misleads the engineer

A junior engineer says "we already do minimisation — we drop obvious PII columns at ingest". Based on chapter 04's decomposition into four dimensions, which option best captures what is missing?

- **A.** Nothing is missing — collection minimisation is the whole of Art. 5(1)(c).
- **B.** The engineer has described one dimension (collection). The chapter names four distinct engineering controls — collection, processing (minimum data in scope for the specific task — projection not `SELECT *`, per-column ACL, pre-encoder redaction, prompt minimisation, top-k discipline), retention (time-boxed, per-sink, with a canary-deletion test), and output (what the model should refuse to generate). Each has its own checkpoint, owner, and failure mode, and GDPR Art. 5(1)(b)+(c)+(e) plus Art. 25(2) + EU AI Act Art. 10(3) + HIPAA §164.502(b) land across them.
- **C.** The engineer has described three of four dimensions; retention is the only missing one.
- **D.** The engineer is correct, and the other three "dimensions" the chapter describes are duplicates of the same obligation.

## Q7 — A retention job that reports no deletions

A retention dashboard shows that the daily deletion job on the prompt-completion log sink has produced zero deletions for the last 95 days. The on-call engineer says "nothing expired, so the job is fine". Based on chapter 04's retention enforcement pattern, which option matches?

- **A.** The engineer is right; no output means no work and no issue.
- **B.** Zero deletions for 90+ days is either correct (nothing expired) *or* broken (the job stopped running). The dashboard must distinguish the two. The chapter's enforcement pattern seeds a *canary* record with an immediate retention deadline into each sink on a schedule and asserts the retention job removes it within the SLA — that is how "silent success" and "silent failure" are told apart.
- **C.** Retention jobs that produce no deletions should be alarmed as errors regardless of cause.
- **D.** The retention job should simply delete 5% of random records every day to prove it is alive.

## Q8 — Deterministic tokens and the shift in residual risk

A design review covers a vault proposal that uses deterministic opaque tokens (same raw value → same token) for `email`, `phone`, and `order_id` so that joins across sinks still work without detokenisation. Based on chapter 05's token-types and failure-modes discussion, which option matches?

- **A.** Deterministic tokens are strictly safer than non-deterministic opaque tokens because they are still opaque.
- **B.** Deterministic tokens let the trainer learn relational signals (same email in two tickets is the same token) without memorising the raw value, but the de-anonymisation risk *shifts* from "what the model memorised" to "who holds detokenise permission on these tokens" and to "cross-sink linkage via joined tokens". Mitigate with per-sink tokenisation keys where join-across-sinks is not needed; record the trade-off in the datasheet.
- **C.** Deterministic tokens leak the raw value directly and should never be used in an AI pipeline.
- **D.** Deterministic vs. non-deterministic tokens is a security concern only; the privacy engineer has no position on it.

## Q9 — Why synthetic data is not automatically outside GDPR scope

A product team argues that a CTGAN-generated tabular set derived from a real customer dataset is "synthetic, therefore not personal data, therefore outside GDPR" and does not need a datasheet. Based on chapter 06's "when synthetic is *regulated* personal data" section, which option matches?

- **A.** The team is right; synthetic data is categorically not personal data.
- **B.** EDPB and ICO are explicit that synthetic data remains personal data when it carries inferred personal data about real individuals, when it can be linked back via side information, or when the generative model has overfit and reproduces real records. The engineering position is to *treat synthetic as personal data by default* and relax the posture only after an audit shows no membership / attribute / reconstruction leak. The synthetic set gets its own datasheet with `synthesiser`, `source_datasets`, and `audit_report_ref` fields, and the audit result is cited.
- **C.** The team is right, but only once the synthesiser is trained with DP-SGD at any ε.
- **D.** Only Synthea-style rule-based synthesisers produce non-personal-data outputs; CTGAN / TabDDPM outputs are always regulated.

## Q10 — The two halves of a synthetic-data audit

A colleague produces a synthetic-data audit that reports only TSTR F1 against a real held-out set, declares the synth "high utility", and closes the audit. Based on chapter 06's "utility / privacy audit — what the audit must cover" section, which option matches?

- **A.** The colleague is done — TSTR is the single most important number; nothing further is required.
- **B.** The audit covers only the utility half. The chapter requires both — a utility half (distributional similarity, TSTR, TRTS, task-specific metrics) and a privacy half (exact-row match, DCR / NNDR, membership-inference AUC via shadow models, attribute-inference AUC, and a singling-out / linkability discussion per the Art. 29 WP 05/2014 shape). A synthetic set that passes utility but leaks membership / attribute information is not a privacy win; both halves and a residual-risk claim are the audit artifact.
- **C.** The audit should report only privacy metrics; utility is the modeller's concern, not the privacy engineer's.
- **D.** TSTR plus exact-row-match is sufficient; DCR, MIA, and attribute-inference are academic concerns.

## Q11 — `compositions.aggregate = "complete"` and what it buys you

A reviewer asks why the CycloneDX ML-BOM for a shipped model should include a `compositions` entry with `aggregate: "complete"`, when the `components` array already lists the training datasets. Based on chapter 07's ML-BOM shape and common-failure-modes discussion, which option matches?

- **A.** It is cosmetic — the schema requires the key but the auditor does not read it.
- **B.** `compositions.aggregate = "complete"` is the *formal claim* that the enumerated training datasets are the *entire* set of training datasets. An auditor relies on this against the "partial provenance" failure mode — the BOM enumerates the dataset you remembered; a second, forgotten dataset is silent. The right-shaped mitigation is a pipeline-emitted BOM with the completeness assertion *verified by a CI test that diffs the pipeline-declared dataset list against the BOM*; fill the assertion only if it is true, because a BOM that falsely claims completeness is worse than no BOM.
- **C.** It is a security-review field (SBOM lineage) with no privacy content; the privacy engineer does not need to set it.
- **D.** It should be left `"incomplete"` by default so the auditor knows to ask for more.

## Q12 — Where ownership on the propagation contract lives

A product team asks whether the privacy engineer *implements* the lawful-basis / purpose columns in the training-ETL and the vector-DB metadata, or only *specifies* them. Based on chapter 08's RACI and "what this role owns / consumes" sections, which option matches?

- **A.** The privacy engineer implements all of it — the peer roles consult.
- **B.** The privacy engineer is **Responsible + Accountable** for *designing / specifying* the propagation contract (chapter 03 schema, job-manifest matcher, enforcement-point map). The peer roles are **Responsible** for implementing it in their repo: `training-pipeline-engineer` in the training-ETL, `rag-engineer` in the vector-DB metadata plumbing, `llm-application-developer` in the prompt + log row. A common anti-pattern is for the privacy engineer to *rewrite* the peer's code to fit the policy — the correct move is to specify the policy as a reviewable contract so the hand-off survives staff changes.
- **C.** The peer roles own everything; the privacy engineer only signs the datasheet at the end.
- **D.** The DPO implements the schema; neither the privacy engineer nor the peers write code.

---

## Answer key

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Chapter 01 ("The four controls this module delivers") enumerates documentation (datasheet + ML-BOM), propagation, minimisation, substitution (vault + synth), and maps each to Art. 5: (a)/(2) for documentation, (b) for propagation, (c)+(e) for minimisation, (f) for vault + tokenisation. Option A conflates mod-103 with mod-111; option C lists adjacent modules the chapter explicitly says this module is *not*. |
| 2 | **B** | Chapter 02's "residual-risk claim — write it like a paragraph, sign it" section is explicit: name scenarios, compensating controls, re-opening triggers, and an accountable human + date. The chapter calls "we have taken appropriate measures and no significant risk remains" a failure to answer and says "specificity wins". |
| 3 | **B** | Chapter 02's "datasheet for a *retrieval* corpus — what differs" section lists tenant scope, chunking, freshness, embedding model + version (with the vec2text caveat), author-consent-to-index, and the right-to-be-forgotten path as the retrieval-specific fields. The chapter also notes that a retrieval datasheet has fewer fields overall but *more* trust-boundary crossings. |
| 4 | **B** | Chapter 03's "granularity trap" section is explicit that `service_improvement` is "too broad to pass review" and `fine_tune_support_assistant_v3` is "specific, auditable, revokable", citing EDPB Opinion 28/2024 and the ICO AI guidance. The chapter also describes the *pre-authorised purpose expansion* pattern as the engineering move when product wants more latitude. |
| 5 | **C** | Chapter 03's matcher section defines three outcomes — `include`, `exclude`, `hard-fail` — and reserves `hard-fail` for "the record carries no basis fields at all, or the basis is unknown. This is a *bug*, not a data-rejection event; it should page the data-platform owner." Silently defaulting to a basis (option D) is exactly the pattern the matcher is designed against. |
| 6 | **B** | Chapter 04 opens by saying minimisation "is one GDPR word that covers four distinct engineering decisions" and names collection, processing, retention, output as its four controls, each with its own checkpoint, owner, and failure mode. The chapter anchors each to Art. 5(1)(b)+(c)+(e) + Art. 25(2) + EU AI Act Art. 10(3) + HIPAA §164.502(b). |
| 7 | **B** | Chapter 04's retention "enforcement pattern" section says "A retention job that produced no deletions in the last 90 days is either correct (nothing expired) or broken (it stopped running) — the dashboard distinguishes" and prescribes a *canary-deletion* test: seed a record with an immediate deadline and assert the retention job removes it within the SLA. |
| 8 | **B** | Chapter 05's "token types — opaque reversible" bullet says the deterministic variant "supports joins and equality checks downstream without detokenisation; the trade-off is that the mapping leaks equality information", and the "failure modes — token-leak via joins" bullet states the risk and the per-sink-key mitigation. Chapter 05's training-integration bullet also notes the de-anonymisation risk *shifts* to "who holds detokenise permission". |
| 9 | **B** | Chapter 06's "when synthetic is *regulated* personal data (yes, often)" section says EDPB and ICO are "clear that synthetic data is *personal data* when: it carries inferred personal data about a real individual; it can be *linked* back via side information; it *reproduces* real individuals' records with high fidelity". The chapter's engineering position is "treat synthetic as personal data by default and relax the posture only after an audit". Chapter 06's "datasheet entry" section adds the three synthetic-specific fields. |
| 10 | **B** | Chapter 06's "utility / privacy audit" section is explicit that the audit has two halves — utility (distributional similarity, TSTR, TRTS, task-specific) and privacy (exact-row match, DCR / NNDR, MIA AUC, attribute-inference AUC, singling-out / linkability discussion) — "both are reported", and the audit closes with a residual-risk claim. The chapter also warns "A synthetic set that fails any privacy metric is leaky". |
| 11 | **B** | Chapter 07's `compositions.aggregate = "complete"` example and the "common failure modes — partial provenance" bullet together say: this assertion is the formal completeness claim, "an auditor relies on this"; mitigate with pipeline-emitted BOM + CI diff; and "fill `compositions.aggregate = complete` only if it is true, because a BOM that falsely claims completeness is worse than no BOM" (chapter 07 exercise-side guidance mirrors this). |
| 12 | **B** | Chapter 08's RACI table marks the privacy engineer R+A on the propagation contract and the three peers R on their respective integrations. The "what this role does *not* own" and "a common anti-pattern" paragraphs call out the specify-not-rewrite shape explicitly and frame it as what lets the hand-off survive staff changes. |
