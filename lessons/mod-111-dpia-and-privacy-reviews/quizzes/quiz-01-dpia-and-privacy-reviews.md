# Quiz 01 — DPIAs, Privacy Reviews, and Audit-Grade Privacy Evidence

**Scope:** every chapter of mod-111 (01–08). Twelve multiple-choice questions, each with one best answer. Pick the option that best matches what the chapters actually teach — not the option that merely sounds like plausible privacy practice. The questions are weighted so that every chapter contributes at least one question and the heaviest-worked chapters (01, 03, 04, 05) carry two.

An answer-key table with per-question explanations is at the bottom; do not scroll until you have committed to an answer for every question.

---

## Q1 — What belongs inside an Article 35 DPIA

A privacy engineer submits a 40-page DPIA for an AI recommendation system. It contains: a systematic description of the processing with a cited DFD, a necessity-and-proportionality section with alternatives considered, a 12-row risk register covering extraction / MIA / inversion / inferred-attribute disclosure and other AI-feared events, a mitigation table with one measure per row citing an evidence artefact, and a residual-risk statement. The DPO is listed as a reviewer in a header, but the body carries no advice, no dates, and no record of disagreement. The DPO co-signs on the day of submission. Based on chapter 01's "(f) DPO consultation record" and "common failure modes" guidance, which option matches?

- **A.** Correct — the five statutory elements (a)–(e) are present and the DPO's named sign-off satisfies Art. 35(2).
- **B.** Wrong. Chapter 01 names six required contents, not five. Art. 35(2) requires the controller to *seek the advice* of the DPO, and Art. 39(1)(c) makes giving DPIA advice an explicit DPO duty. The record must contain: the date the DPO was consulted, the DPO's opinion on necessity / proportionality / risks / mitigations / residual-risk, any disagreement and the controller's response, the DPO's view on whether Art. 36 prior consultation is required, and the DPO's view on the DPIA's review triggers. Chapter 01's "common failure mode" for (f) explicitly names "treating DPO sign-off as a rubber stamp — same-day sign-off with no recorded dialogue" as a finding reviewers will treat as evidence of an immature programme.
- **C.** Correct provided the DPO attaches a one-line "I concur" note before signing.
- **D.** Wrong only because the risk register has 12 rows; the ICO expects 8–15 and more is better.

## Q2 — Article 36 prior consultation

A DPIA for a large-scale AI triage system concludes, after mitigations, that the "inferred-attribute disclosure" row carries a residual risk of *High severity × Moderate likelihood*, with every other row sitting at Low or Moderate. The team's position is that the system can ship on the basis of the strong Art. 32 security posture and the DPO's sign-off, with a note that the DPIA will be reviewed if an incident occurs. Based on chapter 01's "(e) residual risk — the Article 36 gate" section, which option matches?

- **A.** Correct — Art. 36 is only engaged where *every* residual-risk row is High; one High row is the DPIA's own judgement call.
- **B.** Wrong. Chapter 01: "if the DPIA concludes the processing would result in a high risk *in the absence of measures taken to mitigate the risk*, the controller must consult the supervisory authority *before* processing begins. This is 'prior consultation' — a formal engagement with the DPA that can block deployment or require conditions." The statutory language in Art. 36(1) is triggered by residual *high risk*, not by all-rows-high. "High residual risk" is a statutory term; using it commits the controller to Art. 36. The team either strengthens mitigations until the row moves out of High, acknowledges High and schedules the prior consultation, or defers the release. Shipping on the strength of Art. 32 and a DPO sign-off is not the route the regulation offers.
- **C.** Correct provided the DPO explicitly waives the Art. 36 step in writing.
- **D.** Wrong only because the row's likelihood is Moderate — High likelihood would be required to trigger Art. 36 under the WP248 reading.

## Q3 — Where the AI-specific risk register belongs in the ICO template

A new privacy engineer is populating the ICO DPIA template. They place the training-data provenance table in Step 7's sign-off notes, the per-corpus lawful-basis documentation in Step 1's "need for a DPIA" summary, the AI-specific feared-event register (extraction / MIA / inversion / inferred-attribute / Art. 22 harms / prompt-injection exfiltration / DSR loss / drift / operational confidentiality breach) in Step 4's necessity-and-proportionality section, and the mitigation table with ε / δ and MIA advantage measurements in Step 5. Based on chapter 02's walkthrough, which option matches?

- **A.** Correct — the template allows flexible placement provided every section contains some content.
- **B.** Wrong. Chapter 02 pins the sections: Step 2 is "describe the processing" (DFD, RoPA, training-data provenance, per-purpose row, scale, data categories, Art. 22 footprint, training-data provenance for AI specifically); Step 4 is necessity-and-proportionality with lawful basis / alternatives / minimisation / transfers; Step 5 is the risk register — the AI-specific feared-event list belongs here, with 8–15 subject-facing rows; Step 6 is the measures column with concrete mitigations and measured deltas (ε, δ, MIA advantages). The engineer's placement scatters the ICO auditor's reading path — provenance in Step 7 is unreachable, the feared-event register in Step 4 is misfiled, and the mitigations in Step 5 collide with the risk register they are supposed to mitigate.
- **C.** Correct provided an index page at the front cross-references the misplaced sections.
- **D.** Wrong only because the mitigation table with ε / δ and MIA numbers should be Step 7 (sign-off), not Step 6.

## Q4 — The PRAM's problematic-data-action taxonomy

A support-RAG system ingests customer-support tickets to build a retrieval corpus. Subjects created the tickets expecting them to be read by support agents to close the ticket; they were not told the content would be indexed and searched by an AI retrieval system. A data action (B2 — indexing / embedding) is being worked through Worksheet 2. The engineer marks only **Insecurity** on the row, on the reasoning that the Qdrant store is the main confidentiality-sensitive asset. Based on chapter 03's nine-category problematic-data-action taxonomy and the "worked PRAM row" example for B2, which option matches?

- **A.** Correct — marking only the applicable PDA (confidentiality of the embedding store) is the discipline the auditor looks for; the chapter calls out "clerical" tagging as an anti-pattern.
- **B.** Wrong. Chapter 03's worked row for exactly this action lists four PDAs: **Appropriation** (use for AI retrieval is beyond the original ticket-handling expectation), **Insecurity** (embedding store is confidentiality-sensitive), **Re-identification** (nearest-neighbour search on embeddings can recover the subject behind a near-duplicate chunk even if subject_id is scrubbed), and **Unanticipated revelation** (RAG surfaces a document the subject may have forgotten about). The chapter's rule is "Marking every PDA on every action is a sign of lazy work. Marking the PDAs that actually apply, with one-sentence rationale, is the sign of real thought" — but the inverse (marking only one when four apply) is a worse failure, because it leaves the action's actual problems undocumented and un-mitigated.
- **C.** Correct provided the Appropriation PDA is addressed separately in Worksheet 1's framing rather than as a Worksheet 2 row tag.
- **D.** Wrong only because "Surveillance" should be the primary tag (prompt-log retention) rather than Insecurity.

## Q5 — Decomposing data actions for an AI system

A PRAM for a RAG customer-support assistant lists three Worksheet 2 rows: "A. Collection of customer data", "B. AI processing", and "C. Disclosure through outputs". Each row has one or two PDAs tagged, and the author considers the data-action enumeration complete. Based on chapter 03's "data actions — the PRAM's conceptual move" and the engineering decomposition it names (A1–A3 / B1–B6 / C1–C5), which option matches?

- **A.** Correct — three rows mapped onto A / B / C is the canonical shape and shorter PRAMs are easier for the DPO to review.
- **B.** Wrong. Chapter 03 is explicit: "A PRAM that lists fewer than ten data actions for a nontrivial AI system has almost certainly aggregated too aggressively; the point of the decomposition is that each action carries a different combination of problematic data actions, controls, and residual risk." The engineering-useful decomposition is A1 (training-corpus collection per-corpus) / A2 (inference-input collection) / A3 (operational telemetry), B1 (training) / B2 (indexing / embedding) / B3 (inference) / B4 (logging and analytics) / B5 (derivative-product production) / B6 (internal sharing), C1 (subject disclosure) / C2 (third-party disclosure) / C3 (one subject's query revealing another subject's data) / C4 (release of derivatives) / C5 (cross-border transfers). The three-row collapse hides the fact that B2 and C3 each carry PDAs the "AI processing" cell cannot represent — Re-identification lands on B2, not on an aggregated B cell.
- **C.** Correct provided each of the three rows lists all nine PDAs — the fine-grained analysis is done in the PDA column rather than in the row count.
- **D.** Wrong only because the correct top-level decomposition is Collect / Retain / Use / Disclose (four buckets), not A / B / C.

## Q6 — Claiming "anonymous model" under EDPB Opinion 28/2024

A team is drafting the DPIA section that argues their 7B fine-tuned classification model is an *anonymous* model (and therefore the deployment phase is not personal-data processing). Their argument runs: "The model's weights are a mathematical object; there is no database of subjects embedded in them; therefore the model is not personal data." No empirical attack-set results, no "reasonably likely means" analysis, no re-evaluation cadence are cited. Based on chapter 04's "Question 1 — When is an AI model 'anonymous'?" section, which option matches?

- **A.** Correct — the EDPB treats a trained model as categorically non-personal-data; the mathematical-artefact argument is the standard regulator-accepted frame.
- **B.** Wrong. Chapter 04: "The EDPB rejects the position that a trained model is categorically anonymous. It also rejects the position that a trained model is categorically personal data. Instead: **an AI model is anonymous if the likelihood of re-identification — of extracting information about identifiable individuals from the model, by any means reasonably likely to be used by the controller or any other person — is insignificant**." The test is a case-by-case technical evaluation with the burden on the controller. The DPIA must cite design choices (deduplication, PII scrubbing, DP with ε/δ reported, examples-per-subject caps), an empirical extraction / MIA audit with measured advantages, a model-inversion evaluation where relevant, an extraction evaluation against the deployed inference surface, a Recital-26 "reasonably likely means" analysis, and a re-evaluation cadence. The team's argument has none of this; the chapter's claim form — "susceptibility evaluated against [attack set]; measured advantage [number]; re-identification by reasonably likely means is insignificant; re-evaluation scheduled" — is the auditable shape.
- **C.** Correct provided the team adds a one-sentence "no database embedded" claim to each layer of the model card.
- **D.** Wrong only because the anonymity claim must additionally pass Art. 9 scrutiny — special-category inputs render the model non-anonymous regardless of attack results.

## Q7 — The three-step LI test for AI training

A controller is considering legitimate interests as the lawful basis for pre-training a foundation model on a scraped-web corpus. The DPIA's LI section says: "The controller's interest in building a competitive AI product is legitimate; the processing is necessary because other controllers do it; the balancing test is satisfied because the data was publicly available on the web." Based on chapter 04's LI three-step section and the "balancing test" factor list, which option matches?

- **A.** Correct — "publicly available on the web" is a sufficient balancing argument under C-13/16 and C-252/21, which the EDPB opinion incorporates.
- **B.** Wrong. Chapter 04 walks each step with AI-specific content: the purpose test requires a *specific* interest (not "competitive AI product" but e.g. "fraud detection for e-commerce transactions"); the necessity test requires alternatives considered (no personal data at all / less personal data / pseudonymisation at ingest / privacy-enhancing training with measured utility trade-off / smaller model), and "other controllers do it" is not necessity; the balancing test addresses the nature of the data, the scale, the source of the data, the relationship between controller and subject, the subject's reasonable expectations (scraped web content raises these acutely), the reversibility of the processing (once in weights, hard to remove), the safeguards applied, and the potential for harm. Public availability is one factor among many; the EDPB opinion treats it as *reducing but not removing* the subject's privacy interest. A DPIA whose balancing section is one sentence about public availability is failing the test as prose.
- **C.** Correct provided the DPIA additionally cites the robots.txt-respect practice note.
- **D.** Wrong only because the three-step test is actually a four-step test under C-252/21, with "proportionality" added as a separate limb.

## Q8 — HIPAA Breach Notification Rule clock

A business-associate AI vendor discovers on day D=0 that a prompt-log bucket containing clinical-decision-support prompts for 42,000 patients was accessible to an unauthenticated internet endpoint for the past 60 days. The prompts included patient names, conditions, and treatment questions. The bucket was not encrypted at rest. The team's plan: investigate for 90 days, then notify the covered entity, who will then decide about notifying patients and HHS. Based on chapter 05's "Breach Notification Rule — the clock and the obligation" section, which option matches?

- **A.** Correct — the 60-day clock runs for the covered entity and begins when the covered entity (not the business associate) is notified, so 90 days of business-associate investigation before notifying the covered entity is compliant.
- **B.** Wrong. Chapter 05: the Breach Notification Rule (45 CFR 164 Subpart D) requires notification to **affected individuals** without unreasonable delay and in no case later than **60 calendar days** after discovery. §164.410 obligates the business associate to notify the covered entity within 60 days of discovery (the chapter names this as the business-associate's obligation). 42,000 patients exceeds the 500-threshold, so HHS notification is contemporaneous with individual notice and media notification applies where 500+ residents of a State are affected. The PHI is "unsecured" because encryption to HHS specification was not applied, so the breach rule engages in full. A 90-day business-associate investigation blocks the covered entity's 60-day clock and makes both parties non-compliant; the response pattern is contain → scope → notify the covered entity promptly → covered entity runs the subject + HHS + media notifications on the 60-day / contemporaneous / state-500 pathway.
- **C.** Correct provided the business associate's investigation results in a documented low-probability-of-compromise determination under §164.402, which rebuts the breach presumption.
- **D.** Wrong only because the correct clock is 30 days, not 60 days — the chapter mis-states the HIPAA clock.

## Q9 — GLBA Safeguards Rule / Reg S-P notification shape

A broker-dealer's AI underwriting pipeline suffers an incident: unencrypted customer records for 1,200 consumers (including SSNs and account numbers) were exfiltrated. The engineer proposes using the HIPAA 60-day clock as a conservative proxy for the notification deadline. Based on chapter 05's "GLBA Safeguards Rule" and "SEC Regulation S-P 2024 amendment" sections, which option matches?

- **A.** Correct — HIPAA's 60-day clock is conservative for every US sectoral regime and is the safe default when uncertain.
- **B.** Wrong. Chapter 05: the 2023 amendment to the GLBA Safeguards Rule at §314.5 requires financial institutions to notify the FTC of a security event involving the unencrypted customer information of 500 or more consumers "as soon as possible, and no later than **30 days** after the event is discovered." SEC Regulation S-P (2024) requires covered broker-dealers and investment advisers to notify affected customers within **30 days** of determining that a sensitive-customer-information incident occurred (with narrow law-enforcement exceptions). Both clocks are 30 days, not 60; HIPAA as a "proxy" is non-compliant for both. The chapter explicitly notes that a privacy-engineering programme serving a GLBA / Reg S-P institution "must operate to the 30-day clock."
- **C.** Correct provided the exfiltrated records fall under the "financial institution's own records" exemption rather than consumer-information.
- **D.** Wrong only because the GLBA / Reg S-P clock is 15 days, not 30 — the chapter understates the urgency.

## Q10 — What a PET deployment claim must contain

A bundle's PET deployment claim for differential privacy reads, in full: "The recommendation training pipeline uses differential privacy to protect training data. The team is committed to a strong privacy posture." Based on chapter 06's "PET Deployment Claim — parameters and evidence" section and the "DP accountant output as the evidence standard" subsection, which option matches?

- **A.** Correct — a concise, principle-level statement is preferable to parameter-heavy prose that a non-engineer reader will skip.
- **B.** Wrong. Chapter 06: the claim must contain the one-sentence statement of what the PET achieves, the *parameters* that enter the privacy guarantee (ε, δ, clipping C, noise multiplier σ, batch size, number of steps, accountant family, delta target, reported ε at target δ), the *evidence* artefact (accountant log, training manifest, random-seed record, with hashes), the *threat model* (what DP defends against — MIA and, weakly at low ε, extraction; what it does not — model inversion in all cases, compromised training environment), and the *re-evaluation cadence*. The chapter is explicit that "A bundle that lists 'we use differential privacy' without parameters and without evidence has no PET claim." The commitment-prose version passes nothing an auditor can verify.
- **C.** Correct provided the claim additionally names the Opacus library and version — library + commitment is the minimum.
- **D.** Wrong only because the claim should name the ISO/IEC 29100 clause the PET maps to, not the parameters.

## Q11 — ISO/IEC 42001 Clause 8.3 and the DPIA

An organisation seeking ISO/IEC 42001 certification has an existing DPIA, a NIST PRAM output, the chapter-06 bundle, and an ISMS already certified against ISO/IEC 27001. The project lead proposes to produce a *parallel* "AI system impact assessment" document to satisfy Clause 8.3, on the view that the DPIA is a GDPR artefact and the 42001 auditor will want something branded as a 42001 artefact. Based on chapter 07's "privacy-relevant 42001 clauses" and "42001 / 27701 / 27001 composition" sections, which option matches?

- **A.** Correct — 42001 Clause 8.3 requires a distinct "AI system impact assessment" document; a GDPR DPIA cannot double-count.
- **B.** Wrong. Chapter 07: "**Clause 8 (Operation)** — operational planning and control; AI system impact assessment; data management; AI system lifecycle. **Clause 8.3 specifically — AI system impact assessment** — is the clause that points at the DPIA / PRAM artefact as its operational evidence." The 42001 standard is designed to compose with 27001 and 27701; the privacy-engineering programme contributes the DPIA / PRAM / bundle as the privacy slice of the AIMS, and the AIMS documentation references them rather than reproducing them. Chapter 07 is explicit that "a privacy engineer who has built the chapter-06 bundle has 70–85% of what the AICM asks for" and that "if your controller has an ISMS and a PIMS, the overhead of 42001 is primarily the AI-specific operational controls — most of which are the chapter-06 bundle under a different label." A parallel document is duplicated work the standard does not require.
- **C.** Correct provided the parallel 42001 document is a one-page summary pointing back to the DPIA.
- **D.** Wrong only because Clause 8.3 maps to the 27001 risk-treatment plan, not to the DPIA.

## Q12 — The boundary to `ai-evaluation-engineer`

A product team is preparing a release of a new AI underwriting feature. The privacy engineer has produced the DPIA, PRAM, bundle, enterprise-overlay cross-tag, and a one-page release-recommendation note of "proceed with conditions" (naming three mitigations to ship in the next cycle). The product owner asks the privacy engineer to make the final release-go/no-go decision, synthesising privacy residual risk with the safety-engineer's and fairness-engineer's residual-risk notes. The privacy engineer accepts. Based on chapter 08's "why there is a boundary at all" and "what the privacy engineer should not try to own" sections, which option matches?

- **A.** Correct — a privacy engineer with the DPIA, PRAM, and bundle in hand has the strongest cross-domain view and is the natural release-decision owner.
- **B.** Wrong. Chapter 08: "A healthy programme organises around this division. An unhealthy programme asks the privacy engineer to make the release-go/no-go decision; the privacy engineer should notice when the ask arrives and redirect it." The release-assurance / cross-domain evidence synthesis / release-gate design / regulator-facing release methodology are owned at level 35 by `ai-evaluation-engineer`. The privacy engineer's contribution is the hand-off set — DPIA, PRAM, EDPB/CNIL/ICO artefact set, sectoral cross-tag, bundle, enterprise overlay, release-recommendation note — and the escalations (residual risk High, MIA / extraction advantage above threshold, DSR gap, EDPB shift, sectoral obligation newly in scope, drill-surfaced capability gap). Attempting to own the composite release decision is scope creep; the chapter names the right response as "name the scoping problem and advocate for the investment, not to absorb the work and burn out."
- **C.** Correct provided the privacy engineer co-signs with the product owner.
- **D.** Wrong only because the correct owner is the DPO, not the ai-evaluation-engineer — release decisions sit on the controller side.

---

## Answer key

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Chapter 01 names six required DPIA contents, with (f) — the DPO consultation record — a distinct element that the Art. 35(2) / Art. 39(1)(c) stack requires. The record must include dates, opinion, disagreement + response, the DPO's Art. 36 view, and the DPO's trigger-list view. Same-day sign-off with no recorded dialogue is the chapter-named failure mode. |
| 2 | **B** | Chapter 01's residual-risk section: Art. 36 is triggered by residual *high risk* (one or more rows), not by all-rows-high. "High residual risk" is a statutory term. The engineering response is strengthen mitigation → re-measure → or acknowledge High and schedule the prior consultation. Shipping on Art. 32 security and a DPO sign-off is not an available route. |
| 3 | **B** | Chapter 02's section-by-section walkthrough pins the ICO template: Step 2 = describe processing (DFD / RoPA / training-data provenance / purposes / scale / categories / Art. 22); Step 4 = necessity and proportionality (lawful basis, alternatives, minimisation, transfers); Step 5 = risk register (subject-facing feared events); Step 6 = measures with measured deltas and residual-risk reclassification. The engineer's placement scatters the audit-reading path. |
| 4 | **B** | Chapter 03's worked PRAM row for B2 lists exactly four PDAs — Appropriation, Insecurity, Re-identification, Unanticipated revelation — each with a one-sentence rationale. The chapter's discipline is "apply intellectually, not clerically": mark the PDAs that apply with rationale, not every PDA. Marking only one when four apply leaves the action's actual problems undocumented. |
| 5 | **B** | Chapter 03's data-action decomposition is A1–A3 / B1–B6 / C1–C5 — a finer grain than Collection / Processing / Disclosure. "A PRAM that lists fewer than ten data actions for a nontrivial AI system has almost certainly aggregated too aggressively." The three-row collapse hides the PDA shape (Re-identification on B2 is invisible in an aggregated "AI processing" row). |
| 6 | **B** | Chapter 04's Question 1: the EDPB rejects both categorical-anonymous and categorical-personal-data. Anonymity is a case-by-case technical evaluation on the Recital 26 "reasonably likely means" standard. The DPIA cites design choices, an empirical attack-set result, a model-inversion / extraction audit, the reasonably-likely-means analysis, and a re-evaluation cadence. "No database embedded" is not evidence. |
| 7 | **B** | Chapter 04's three-step LI section applies C-13/16 and C-252/21 to AI-specific facts: purpose must be *specific*, necessity requires alternatives considered (DP, federated, pseudonymisation, smaller model), balancing considers data nature / scale / source / relationship / reasonable expectations / reversibility / safeguards / potential harm. Public availability is one factor among many, not a sufficient balancing argument. |
| 8 | **B** | Chapter 05's Breach Notification Rule section: individual notification is within 60 calendar days of discovery; §164.410 obligates the business associate to notify the covered entity within 60 days; 500+ triggers HHS contemporaneous notification and media notification per state. The PHI was unencrypted, so the "unsecured" qualifier engages the rule. A 90-day BA investigation breaks the clock on both sides. |
| 9 | **B** | Chapter 05's GLBA Safeguards §314.5 is a 30-day FTC-notification clock for unencrypted customer information of 500+ consumers; SEC Regulation S-P 2024 is a 30-day customer-notification clock for sensitive-customer-information incidents. The chapter calls this out explicitly: "faster than HIPAA's 60 days; a privacy-engineering programme serving a GLBA / Reg S-P financial institution must operate to the 30-day clock." |
| 10 | **B** | Chapter 06's PET-claim section: the one-sentence claim, the parameters (ε, δ, C, σ, batch, steps, accountant, delta target, reported ε), the evidence (accountant log, training manifest, seed record, hashes), the threat model (what it defends against and what it does not), and the re-evaluation cadence. The sample excerpt in the chapter shows exactly what the accountant-output record should look like. A commitment-prose claim is nothing an auditor can verify. |
| 11 | **B** | Chapter 07's "privacy-relevant 42001 clauses" names Clause 8.3 as the clause that points at the DPIA / PRAM artefact as its operational evidence. The 42001 / 27701 / 27001 composition is explicit — the horizontal controls are satisfied by the existing ISMS / PIMS, and 42001's marginal cost is the AI-specific slice. Producing a parallel document duplicates work the standard does not require. |
| 12 | **B** | Chapter 08's "why there is a boundary at all" and "what the privacy engineer should not try to own" sections are explicit: the release-go/no-go decision sits with `ai-evaluation-engineer` at level 35; the privacy engineer contributes the hand-off set and escalates specific conditions (High residual risk, MIA advantage over threshold, DSR gap, EDPB shift, newly-applicable sectoral obligation, drill-surfaced capability gap). Accepting the composite decision is scope creep the chapter warns against. |

## Chapter coverage

| Chapter | Question(s) |
|---------|-------------|
| 01 — Authoring an Art. 35 DPIA | Q1, Q2 |
| 02 — ICO DPIA template walkthrough | Q3 |
| 03 — NIST PRAM and NIST Privacy Framework | Q4, Q5 |
| 04 — EDPB Opinion 28/2024 and CNIL AI sheets | Q6, Q7 |
| 05 — HIPAA, GLBA, SP 800-53 PT family | Q8, Q9 |
| 06 — Regulator-facing privacy bundle | Q10 |
| 07 — CSA AICM and ISO/IEC 42001 AIMS | Q11 |
| 08 — Boundary to `ai-evaluation-engineer` | Q12 |
