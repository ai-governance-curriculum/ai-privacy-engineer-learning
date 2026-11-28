# Quiz 01 — Privacy Frameworks, Laws, and the Privacy-Engineer Position

**Scope:** every chapter of mod-101 (01–08). Ten multiple-choice questions, each with one best answer. Pick the option that best reflects what the chapters actually teach — not the option that merely sounds correct in general privacy practice.

An answer key with per-question explanations is at the bottom; do not scroll until you have committed to an answer for every question.

---

## Q1 — The engineer's reading pass

A product team asks whether a new RAG assistant "ships us into GDPR Art. 22". Chapter 01 says a mature answer does *not* reduce to yes / no. Which of the following is the shape of the engineer's answer the chapter recommends?

- **A.** State that the final call belongs to the DPO and decline to analyse the question further.
- **B.** Cite the article hook (Art. 22(1)), state the exception relied on, name the human-intervention / contestation / meaningful-information surface, and point to the DPIA section, test harness, and meaningful-information artifact that back the position.
- **C.** Reply "yes, because any LLM output is automated decision-making" and open an incident ticket.
- **D.** Reply "no, because a human can always click through the suggestion" and close the question.

## Q2 — Mapping GDPR Art. 17 into an AI data flow

Chapter 02 (reinforced by chapter 01) ranks the cost of honouring an erasure request across the AI-system data flow. Which of the following orderings — from *cheapest-to-honour* to *hardest-to-honour* — matches the chapter's reading?

- **A.** Application database → retrieval index / embeddings → logs → model weights / LoRA deltas.
- **B.** Model weights → logs → retrieval index → application database.
- **C.** Retrieval index → application database → model weights → logs.
- **D.** Logs → model weights → application database → retrieval index.

## Q3 — Art. 22 and the `SCHUFA` tightening

A credit-scoring system auto-produces a numeric score; a loan officer then meets with the applicant and makes the final grant / deny decision. Based on chapter 02's reading of the CJEU `SCHUFA` (C-634/21) line, which statement is correct?

- **A.** Because a human makes the grant decision, the scoring is outside Art. 22 and no human-intervention surface is required.
- **B.** Because the score is calculated automatically and plays a determining role in the grant decision, the scoring itself is Art. 22 processing — the team must engineer either a genuine meaningful-human-review artifact for the score, or build the Art. 22 human-intervention / contestation / meaningful-information surface.
- **C.** Art. 22 does not apply because credit is a contract-necessary basis, which is self-executing.
- **D.** Art. 22 applies only to fully unsupervised LLM agents and does not reach classical scoring models.

## Q4 — Where "appropriate security" meets membership inference

Chapter 03 positions the EU AI Act Art. 15 cybersecurity clause as the article that explicitly names privacy attacks on models. Which statement best matches how the chapter uses Art. 15 in practice?

- **A.** Art. 15 supersedes GDPR Art. 32 — once Art. 15 evidence exists, no Art. 32 evidence is required.
- **B.** Art. 15 names membership inference, model inversion, and extraction as cybersecurity threats, so the `mod-105` MIA / LiRA / extraction harness is directly readable as Art. 15 evidence; a documented DP (ε, δ) budget is Art. 15 evidence as well.
- **C.** Art. 15 is a transparency article and has no cybersecurity content.
- **D.** Art. 15 applies to GPAI models only; high-risk-AI providers rely on Art. 10 for all cybersecurity-adjacent evidence.

## Q5 — Why Art. 72 matters for privacy engineering

Chapter 03 positions EU AI Act Art. 72 (post-market monitoring) as "the privacy-monitoring interface". Which statement best captures what that means for a privacy engineer's work?

- **A.** Art. 72 lets providers skip the DPIA for high-risk AI systems if monitoring is in place.
- **B.** Art. 72 justifies privacy monitoring as a product requirement, not a one-time DPIA — DSR volume, PII-pipeline F1 drift, retrieval-ACL negative-test pass rate, scheduled MIA / extraction re-runs, consent-propagation integrity, and logging-policy compliance belong in the post-market plan.
- **C.** Art. 72 only applies to GPAI with systemic risk; non-GPAI providers have no monitoring duty.
- **D.** Art. 72 requires continuous external auditing but does not touch engineering telemetry.

## Q6 — The CCPA sensitive-data default vs. the state matrix

Chapter 04 highlights a specific shape difference between the CCPA's handling of sensitive personal information and how most other enacted state comprehensive privacy laws handle sensitive data. Which option states that difference correctly?

- **A.** CCPA requires opt-in to process sensitive personal information; most other state laws allow processing without opt-in.
- **B.** CCPA gives the consumer a right to **limit use and disclosure** of sensitive personal information (opt-out of secondary use); most other state laws require **opt-in consent** to process sensitive data.
- **C.** CCPA and all state laws require opt-in consent identically.
- **D.** CCPA and all state laws require opt-out identically.

## Q7 — HIPAA de-identification paths

A hospital network wants to use clinical narratives to fine-tune an LLM for clinician decision support. They want the fine-tuning to see week-of-admission and three-digit ZIP, which Safe Harbor would strip. Which path does chapter 05 point to, and what is the engineer's deliverable?

- **A.** Safe Harbor is the only permitted path; the project must downgrade features to year-only and state-only.
- **B.** Expert Determination under 45 CFR 164.514(b)(1) — a qualified expert documents that the risk of re-identification is very small for the specific data, and the engineer builds / tests the statistical-disclosure-control pipeline (e.g., k-anonymity / l-diversity / t-closeness) with motivated-insider and public-dataset-linkage probes; the expert memo is retained.
- **C.** HIPAA does not apply to AI training; any de-identification path is optional.
- **D.** Limited Data Set is the only permitted path; no Data Use Agreement is needed.

## Q8 — EDPB Opinion 28/2024 and the "anonymous model" claim

Chapter 06 translates EDPB Opinion 28/2024 into an engineering consequence for any "anonymous model" claim. Which option is correct?

- **A.** A model is anonymous if the training dataset was anonymised, regardless of subsequent memorisation or inference risk.
- **B.** A model trained on personal data is anonymous only when, considering all means reasonably likely to be used (including memorisation / extraction / inference attacks), the likelihood of direct or indirect identification is *insignificant* — making the MIA / extraction / inversion / attribute-inference harness (`mod-105`) the evidence base the claim rests on.
- **C.** Opinion 28/2024 forbids the use of legitimate interests as a legal basis for AI-model development in all cases.
- **D.** Opinion 28/2024 applies only to GPAI with systemic risk.

## Q9 — One pipeline, many audits

Chapter 07 argues the enterprise-privacy-program layering (NIST PF, PRAM, ISO/IEC 29100, ISO/IEC 27701, ISO/IEC 42001) produces a compound effect when the engineering team does one specific thing. Which statement captures the chapter's point?

- **A.** Each framework needs its own dedicated pipeline, so a privacy program runs multiple parallel pipelines — one per framework.
- **B.** Only ISO/IEC 27701 certification matters once achieved; the other frameworks are redundant.
- **C.** The team runs **one** control catalogue, and each control is tagged with the frameworks and regulations it discharges — one engineering effort yields evidence usable across GDPR, EU AI Act, NIST PF, ISO/IEC 27701, HIPAA, GLBA, and more.
- **D.** NIST PRAM replaces the DPIA under GDPR Art. 35.

## Q10 — The deferral contract on the governance ladder

Chapter 08 frames three handoff scenarios. In the "privacy incident fires" handoff, which statement matches what the AI Privacy Engineer (L30) *does* and *does not* own?

- **A.** The AI Privacy Engineer runs host / network forensics and owns the supervisory-authority notification decision.
- **B.** The AI Privacy Engineer scopes the AI-system technical slice (which sinks, which subjects, what was leaked, what the model can reconstruct), runs the technical investigation (log review, MIA re-check, extraction-probe re-run), and hands a scoping memo to the DPO + legal + SecOps — notification decisions belong to DPO / legal, forensics to SecOps / DFIR, supervisory-authority communication to the Head of AI Governance.
- **C.** The AI Privacy Engineer owns the incident end-to-end, including board-level communication.
- **D.** The AI Privacy Engineer is the DPO under GDPR Art. 37–39 and therefore owns statutory notification clocks personally.

---

## Answer key

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Chapter 01's "what a mature reading looks like" worked example answers Art. 22 with the exact shape in option B — article hook, exception, safeguards surface, and pointers to DPIA section / test harness / meaningful-information artifact. Option A is wrong because the engineer still owns the engineering surface even though the DPO owns the legal position. |
| 2 | **A** | Chapter 01's Example 2 and chapter 02's Art. 17 section explicitly rank erasure as "cheap on an app DB", "medium" on retrieval / embeddings and logs, "hard" on fine-tune deltas, and "very hard" / weights-level on model weights — matching option A's ordering. |
| 3 | **B** | Chapter 02's Art. 22 section cites CJEU `SCHUFA` (C-634/21) for the rule that automated credit-score calculation is Art. 22 processing even if a human makes the final grant decision, and tells the engineer to produce either a genuine meaningful-human-review artifact or the Art. 22 human-intervention / contestation / meaningful-information surface. |
| 4 | **B** | Chapter 03's Art. 15 section explicitly names membership inference, extraction, inversion, and model-flaw / poisoning / adversarial-example classes as the Act's cybersecurity threats, and positions the `mod-105` harness plus the DP accountant log as the Art. 15 evidence base. Art. 32 and Art. 15 compose — neither supersedes the other (the chapter's "What Art. 10 / 15 / 72 do *not* do" section). |
| 5 | **B** | Chapter 03's Art. 72 section lists the privacy-slice signal set — DSR volume + resolution time, PII-pipeline F1 drift, retrieval-ACL negative-test pass rate, MIA / extraction cadence, consent-propagation integrity, privacy-incident rate, logging-policy compliance — and frames Art. 72 as the hook to argue ongoing privacy monitoring is a product requirement rather than a one-time DPIA. |
| 6 | **B** | Chapter 04's "Where the states diverge from CCPA" section says the CCPA's sensitive-data default is a *right to limit use*, while most other state laws require *opt-in consent* to process sensitive data — a meaningful shape difference the engineering pipeline must honour per state. |
| 7 | **B** | Chapter 05's "De-identification — Safe Harbor vs. Expert Determination" section says AI systems routinely need Expert Determination (45 CFR 164.514(b)(1)) because the intended use needs more granular data than Safe Harbor permits (e.g., dates smaller than year, geography smaller than state); the engineer builds / tests the SDC pipeline against motivated-insider and public-dataset-linkage probes and retains the Expert-Determination memo. |
| 8 | **B** | Chapter 06's "EDPB Opinion 28/2024 on AI models" section translates Question 1 of the Opinion directly: an AI model trained on personal data is anonymous only when, given all means reasonably likely to be used, the likelihood of direct or indirect identification (including via memorisation / extraction / inference) is *insignificant*, and the `mod-105` harness is the evidence base that supports the judgement. |
| 9 | **C** | Chapter 07's "Composing the four standards" section states the compound effect precisely: one control catalogue, tagged with the frameworks and regulations it discharges, so a single engineering effort (e.g., one PII-redaction pipeline control) serves GDPR, EU AI Act, NIST PF, ISO/IEC 27701, HIPAA, and GLBA audits simultaneously. |
| 10 | **B** | Chapter 08's Handoff 3 ("a privacy incident fires") spells out exactly this split — the L30 engineer runs the AI-system technical scoping and investigation and hands the scoping memo to DPO + legal + SecOps; notification decisions belong to DPO / legal, forensics to SecOps / DFIR, supervisory-authority communication to the Head of AI Governance. The chapter's "Out of scope" section explicitly notes this role is *not* the DPO. |
