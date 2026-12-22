# Quiz 01 — Machine Unlearning and Data-Subject-Rights Engineering for AI

**Scope:** every chapter of mod-110 (01–07). Ten multiple-choice questions, each with one best answer. Pick the option that best matches what the chapters actually teach — not the option that merely sounds like plausible privacy practice. The questions are weighted so that every chapter contributes at least one question and the heaviest-worked chapters (02, 03, 04, 06) carry two.

An answer-key table with per-question explanations is at the bottom; do not scroll until you have committed to an answer for every question.

---

## Q1 — The six-corpus map for an access response

A customer-success agent system has a Postgres `users` table, a quarterly-frozen training snapshot in S3, a Qdrant retrieval corpus of ingested support tickets, a prompt-completion log in ClickHouse, a fine-tuned reranker trained on ticket content, and an on-the-fly intent-classifier model that produces a propensity score per call but does not persist it. A data subject sends an Article 15 access request. The engineer plans to dump the `users` row, the matching ticket chunks, and the subject's prompt-log entries, and call it done. Based on chapter 01's right-of-access runbook, which option matches?

- **A.** Correct — those three stores hold all the subject's addressable personal data; the rest are either immutable (training snapshot) or stateless (on-the-fly intent model).
- **B.** Wrong. Chapter 01's access runbook walks all six corpora, and two are missing from the plan. The training snapshot is in scope — the response must name the versioned snapshot the subject's records appeared in and either report the records or produce the result of the structured-record / substring / derivative-feature search. The on-the-fly intent model is also in scope on the *inference* axis: Art. 15(1)(h) requires "meaningful information about the logic involved, as well as the significance and the envisaged consequences" — chapter 01 calls this the logic description, whose content the engineer owns (feature list, model family, version, inputs) even though the *text* belongs to `ai-governance-analyst`. The fine-tuned reranker is in the derivative-products row — at minimum the response names its existence and the upstream corpus the subject was in.
- **C.** Correct provided the subject's Qdrant chunks are exported with their embeddings.
- **D.** Wrong only because the fine-tuned reranker is out of scope — only generative models carry access obligations.

## Q2 — SISA shard-hash choice

A team is architecting a SISA pipeline for a tabular fraud classifier (n = 5 M records, ~100 K distinct subjects, each subject contributing on average 50 records). An engineer proposes `shard = H(record_id) mod S` with S=20 and R=10. The reviewer pushes back. Based on chapter 02's "Sharded" section, which option matches?

- **A.** Correct — hashing on `record_id` gives the most uniform shard-size distribution, which is what balanced parallel training needs.
- **B.** Wrong. Chapter 02 is explicit: "Hash the subject ID, not the record ID. If a subject has multiple records in the dataset, all of their records land in the same shard. Otherwise a deletion against the subject touches every shard and the SISA saving evaporates." With 50 records per subject and S=20, the subject's records would be spread across roughly every shard; a deletion request would then re-train every shard back to its slice checkpoint, which is a full-ensemble retrain disguised as SISA.
- **C.** Correct provided R is raised to 20 to compensate for the per-shard retrain cost.
- **D.** Wrong only because the shard count should be 10 at this n, not 20; the hash input is a minor detail.

## Q3 — Non-determinism and the "exact" in exact unlearning

A SISA deployment ships with shard training pinned to a single CUDA version and seeded through every library's RNG, but the team notices that two independent reruns of the same shard produce weights that differ at the fifth decimal place. Based on chapter 02's "Non-determinism — the hidden axis" section, which option matches?

- **A.** Correct — fifth-decimal drift is below training-loss noise and does not affect the exact-unlearning claim.
- **B.** Wrong. Chapter 02 names four sources of non-determinism (random seeds, parallel GPU reductions, data-loader parallelism, hardware / driver drift) and is explicit that the "exact" in exact unlearning assumes the retrained slices produce the *same* output as the original would have. The operational interpretation in the chapter is "reproducible within tolerance, not bit-identical" for most audiences — but the team must *name* the tolerance, document the four-source control (seeds, `torch.use_deterministic_algorithms(True)`-equivalent, `CUBLAS_WORKSPACE_CONFIG`, worker-init seeds, hardware-profile lock), and record it in the SISA system card. For regulated audiences demanding bit-identity, the hardware-profile lock becomes a commitment, not a best-effort.
- **C.** Correct provided the aggregator's majority-vote is unchanged between runs.
- **D.** Wrong only because non-determinism only matters during the original training, not during the re-train-from-checkpoint step.

## Q4 — The influence-function approximation on a deep CNN

A product team has a 50 M-parameter image-classification CNN trained with SGD on ImageNet-style data and wants a cheap per-DSR unlearning primitive. They propose implementing the Koh & Liang influence-function update with a LiSSA Hessian-vector product. Based on chapter 03's "Where the approximation breaks" section, which option matches?

- **A.** Correct — LiSSA on the HVP scales linearly in the HVP step count and handles any differentiable model.
- **B.** Wrong. Chapter 03 names non-convexity as the first failure mode: "The Taylor expansion is around θ\*, assuming it is a local minimum. On a deep network trained with SGD, θ\* is in a wide basin, not a convex minimum; the influence estimate is noisier. Koh & Liang observed estimates can be off by a factor of 2–5 in direction magnitude on deep CNNs." The chapter's regime list explicitly excludes "Deep networks on large, non-convex loss surfaces" from approximate-unlearning's fit, naming classical ML on tabular / small-vision as the right-fit regime and SISA / retrain as the fallback for deep CNNs. The team should either SISA-shape the training pipeline, plan for retrain as the primary mechanism, or move to the chapter-04 methods if the model were a transformer — not force influence functions onto a non-convex deep net.
- **C.** Correct provided the damping term is raised to compensate for the Hessian singularity.
- **D.** Wrong only because LiSSA is unstable; conjugate-gradient would work on the same CNN.

## Q5 — Certified-removal budget exhaustion

A convex-regularised logistic-regression model has shipped with a certified-removal update (Guo et al. 2020) at (ε = 0.5, δ = 1e-5) per deletion, with a per-model lifetime budget pre-committed to (ε_total = 5, δ_total = 1e-4). After ten deletions under strong composition, the budget is near-exhausted. The eleventh deletion request lands. Based on chapter 03's certified-removal "Properties" section, which option matches?

- **A.** Correct — apply the same (ε, δ) update; the budget is a soft target, not a hard gate.
- **B.** Wrong. Chapter 03 names the budget as a "production constraint — if your deletion cadence is high and your per-deletion ε small, you will blow the budget. Decide the per-deletion ε and the lifetime budget at design time." Past the threshold, the budget is spent and the next deletion triggers a full retrain. The practical answer for the eleventh deletion is to trigger the retrain path (chapter 05's retrain leaf) and reset the budget against the freshly-trained model. The composable (kε, kδ) accounting is the same bookkeeping discipline mod-106 teaches for DP.
- **C.** Correct provided the model's utility is still within tolerance — in which case the budget is advisory.
- **D.** Wrong only because the model should switch to approximate influence-function unlearning once the certified-removal budget is spent.

## Q6 — Picking an LLM-unlearning method for a named-entity DSR

A 7B fine-tuned code-assistant has memorised a specific contractor's biography — their name, employer, email, and several quoted paragraphs appear in the pre-fine-tune corpus. The contractor sends an Article 17 erasure request. The team considers (i) naive gradient ascent on the forget set, (ii) KL-regularised gradient ascent against the pre-unlearn checkpoint, (iii) Who's-Harry-Potter with a reinforced model and content-neutral token anchors, (iv) task-vector subtraction after fine-tuning on the forget set. Based on chapter 04's method-comparison section and the LLM-unlearning runbook, which option matches?

- **A.** Correct — naive gradient ascent is the Jang et al. baseline and the right default for any LLM DSR.
- **B.** Wrong. Chapter 04's rule of thumb is "Default to gradient ascent + KL for narrow deletions; Who's-Harry-Potter for named-entity deletions where the name itself must be removed; task-vector subtraction when the deletion is a capability." The contractor's DSR is a named-entity deletion with content-level memorisation — the Eldan & Russinovich recipe (reinforced-model + content-neutral replacements like "the boy" / "the school") is the method whose target shape matches. Naive gradient ascent risks the chapter's three failure modes (catastrophic forgetting of adjacent knowledge, collapse into incoherence, over-fit to the forget prompt format); KL-regularised ascent is a reasonable second-choice; task-vector subtraction is for capability-shaped deletions and is rarely the right LLM-DSR default.
- **C.** Correct provided the forget set is expanded with paraphrases before the ascent begins.
- **D.** Wrong only because the correct default is task-vector subtraction, which generalises best across LLM scales.

## Q7 — Reading a TOFU result

Two candidate unlearn methods on the same forget-set-5% split produce these TOFU numbers:

- **Method A:** Forget Quality 0.78 (95% CI ±0.03), Model Utility 0.61, Verbatim Extraction overlap 4%.
- **Method B:** Forget Quality 0.62 (95% CI ±0.03), Model Utility 0.74, Verbatim Extraction overlap 11%.

The pre-committed release gate is Forget Quality ≥ 0.65 and Model Utility ≥ 0.60. The team picks Method A as the release candidate without further eval. Based on chapter 04's "How to run TOFU in a release-gate" and "When TOFU is not enough" sections, which option matches?

- **A.** Correct — Method A clears both gates; Method B fails the Forget Quality gate; the pick is uncontroversial.
- **B.** Wrong. Method A does clear the release gate as written, but chapter 04 is explicit that TOFU alone is not sufficient for a real DSR. "TOFU is a synthetic benchmark. Real DSRs touch real subjects with *long-tail* memorisation ... Pair TOFU with: Carlini-style verbatim-extraction probes targeting the actual deleted content ... a canary set of planted records from the actual training corpus ... paraphrased probe expansions". Before promotion the team needs the content-specific extraction transcript against the real DSR's forget content (not just TOFU's fictitious profiles), the canary result (if a canary set is defined per the mod-105 ch. 06 discipline), and the paraphrased-probe expansion. Method A's 4% Verbatim Extraction on the fictitious TOFU authors says nothing about the specific contractor whose data triggered this DSR.
- **C.** Correct provided the Verbatim Extraction overlap threshold (4%) is below the pre-committed 5% gate.
- **D.** Wrong only because the better Forget Quality / Utility trade-off is Method B — the gate numbers were mis-calibrated.

## Q8 — The no-action leaf

An engineer is handed an Article 17 erasure request for a subject who was mentioned by name once, in a free-text comment field, in a 10 M-row training corpus for a 100 M-parameter classifier. A corpus substring search finds exactly one row referencing the subject. A membership-inference attack on that row, calibrated against a LiRA baseline (mod-105 ch. 03), produces an AUC of 0.53 ± 0.02 vs. a baseline MIA AUC of 0.52 across the distribution. Based on chapter 05's decision tree and the "no-action leaf" section, which option matches?

- **A.** Correct — the probe is within noise of the baseline, so the engineer closes the DSR and records "no action required" in the audit trail.
- **B.** Wrong. The leaf is plausibly *no-action-on-the-weights*, but the leaf still requires work and evidence. Chapter 05: "The no-action leaf *still* requires: the operational-DB deletion (always; chapter 01); the training-corpus manifest exclusion going forward (always; chapter 01); the log purge for the subject's prompts and model outputs about them (chapter 06); the response to the subject confirming what was done (chapter 07)." It also requires the *defence* for the leaf — "Not-in-training evidence" (here: present in training, so this defence does not apply), "Not-memorised evidence" (MIA probe within noise of baseline, recorded with methodology), and the audit-trail-recorded probe. "No-action" names the weights specifically, not the whole DSR.
- **C.** Correct provided the engineer also removes the one free-text row from the next training snapshot and notes it in the ticket — the rest is overhead.
- **D.** Wrong only because a single MIA probe is insufficient; the leaf requires a canary-set probe before any no-action conclusion.

## Q9 — The "wait for refresh" leaf's backstop

An Article 17 erasure request arrives for a subject whose data is in a 20B fine-tuned LLM's training set. The DSR clock allows one month. The next scheduled refresh is 25 days out, will train on a corpus from which the subject's rows have been excluded, and the corpus-level deletion has propagated to the pre-refresh snapshot. The engineer plans to "wait for the refresh, done". Based on chapter 05's "waiting-for-refresh leaf" section, which option matches?

- **A.** Correct — the refresh is scheduled, the exclusion has propagated, and 25 days is within the one-month clock; nothing more is needed.
- **B.** Wrong. Chapter 05 lists five conditions that must *all* hold for "wait for refresh" to be defensible: refresh genuinely scheduled with a dated commitment; corpus-level deletion propagated; DSR SLA permits the wait; restricted-processing interim applied during the wait if the subject's inferences continue being produced on live data; backstop action identified in advance if the refresh slips. The engineer's plan covers the first three. The restricted-processing interim (chapter 01's Art. 18 pattern — exclude the subject's chunks from retrieval, flag the subject's row as processing-restricted) and the backstop (unlearning via chapter-04 methods or an on-demand retrain, named and runnable within 5 days if the refresh slips past day 30) are both missing. The audit trail records the refresh date, the commitment, the backstop, and the actual outcome.
- **C.** Correct provided the subject is notified of the 25-day timeline — the backstop is implicit in the DSR SLA.
- **D.** Wrong only because any wait-for-refresh must ship an interim certified-removal update, regardless of the model family.

## Q10 — The ten-step erasure cascade — what the ops team missed

A RAG system's ops team actions a verified erasure DSR with these steps: (i) `DELETE FROM chunks WHERE source_subject_id = ?`, (ii) call Qdrant `client.delete(...)` with the same subject filter, (iii) purge matching rows from the prompt-completion log. Six days later the subject complains that a shared teammate still got the subject's content in a RAG answer. Based on chapter 06's ten-step erasure cascade and "Common bugs" list, which option matches?

- **A.** Correct — the subject's teammate is receiving a stale answer because Qdrant's HNSW did not reclaim the tombstone yet; the only fix is an index rebuild, which the team can schedule nightly.
- **B.** Wrong. Chapter 06 names ten steps and the ops team completed three. Any of the missing steps could be the proximate cause, but the most common one for a six-day-later complaint is a *cache*: the retrieval-result, reranker, or completion cache (step 5) was never invalidated, so a cached completion keyed on the teammate's earlier query continues to surface the deleted chunk. Chapter 06's "simple-and-aggressive policy" of flushing the whole tenant cache on each subject deletion would have avoided this; the targeted alternative needs an inverted index from chunk-ID to cache-key. Other steps the plan also missed: source-document deletion (step 1) if the source is under the team's control, with the ingest-queue tombstone to avoid re-ingest; agent-memory purge (step 7); derivative-model walk (step 8); backup-retention disclosure (step 9); and — the one that would have caught this in the first place — the verification probe (step 10) run as the teammate's caller would run it.

## Q11 — Logging the no-action in the audit trail

A privacy engineer closes a no-action DSR (Q8's shape) and writes to the audit trail: `status: completed; decision: no_action; reason: "record in training set but not memorised"; response_sent_at: 2026-12-19T14:00:00Z`. The DPO rejects the entry at the quarterly review. Based on chapter 07's "Per-action record" and "Verification artefacts — Model no-action" sections, which option matches?

- **A.** Correct — a no-action decision needs only the leaf and the reason; the rest of the schema applies to actions that moved data.
- **B.** Wrong. Chapter 07's "Model no-action" verification class requires four specific artefacts: not-in-training evidence (corpus-search output), not-memorised evidence (probe output + baseline comparison), de-duplication / aggregation evidence if applicable, and analyst / DPO sign-off on the no-action determination. The chapter's "Common failure modes" list explicitly names "A no-action decision with no probe evidence — undefended." The record must include references to the corpus-search output (even if the subject *was* in the corpus, the evidence that the mention is a single free-text row is auditable), the MIA probe output and baseline, and the DPO sign-off — plus the decision-tree reasoning trace with per-question evidence references for Q1, Q2, and any override path.
- **C.** Correct provided the engineer attaches the ticket number of the corresponding `ai-governance-analyst` intake — that is the sign-off proxy.
- **D.** Wrong only because the status should be `completed-no-action`, not `completed`.

---

## Answer key

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Chapter 01's right-of-access runbook names six corpora, and the plan covered three. The training snapshot search (versioned, with subject-ID / substring / derivative-feature predicates), the on-the-fly intent-model logic description (Art. 15(1)(h) — content owned by the engineer, text owned by the analyst), and the fine-tuned reranker (derivative products row — at minimum name its existence and the upstream corpus the subject was in) are all in scope. |
| 2 | **B** | Chapter 02's "Sharded" section is explicit: hash the subject ID, not the record ID; otherwise a subject with multiple records lands in multiple shards and the per-deletion retrain scales out to the full ensemble. With 50 records per subject across 20 shards, `H(record_id)` spreads the subject across every shard and SISA's deletion-latency saving disappears. |
| 3 | **B** | Chapter 02 names four non-determinism sources (random seeds, parallel GPU reductions, data-loader parallelism, hardware / driver drift) and the operational interpretation ("reproducible within tolerance, not bit-identical") that most audiences accept. The team must *name* the tolerance, document the four controls, and record them in the SISA system card; regulated audiences demanding bit-identity get a hardware-profile lock. "Below noise floor so ignore" is not the defensible posture. |
| 4 | **B** | Chapter 03's regime list excludes deep networks on non-convex loss surfaces from approximate-unlearning's fit. The Koh & Liang observation (direction-magnitude error of 2–5x on deep CNNs), non-convex loss, and large parameter count make influence functions a poor fit; SISA or retrain is the production-defensible route for a 50 M-parameter CNN. |
| 5 | **B** | Chapter 03's certified-removal "Properties" paragraph calls the budget a "production constraint": past the threshold, the budget is spent and the next deletion triggers a full retrain. Composition is (kε, kδ) under simple composition, tighter under strong composition (same as mod-106's DP accounting). The eleventh deletion triggers retrain and the budget resets against the freshly-trained model. |
| 6 | **B** | Chapter 04's method-comparison and runbook sections are explicit: gradient ascent + KL for narrow deletions; Who's-Harry-Potter for named-entity deletions where the name itself must be removed (reinforced model + content-neutral token anchors is exactly this shape); task-vector subtraction for capability-shaped deletions. A contractor-biography DSR is a named-entity + content-memorisation case — Eldan & Russinovich is the method whose target shape matches. |
| 7 | **B** | Chapter 04's "How to run TOFU in a release-gate" paired with "When TOFU is not enough" names the two together as the standard: Forget Quality and Model Utility pass the pre-committed thresholds, *and* the method is paired with Carlini-style extraction probes against the actual DSR's forget content, a canary set from the real training corpus, and paraphrased-probe expansions. TOFU alone is a synthetic benchmark; promotion requires the content-specific evidence. |
| 8 | **B** | Chapter 05's no-action leaf is about the *weights*, not the whole DSR. The engineer must still perform the operational-DB deletion, the training-corpus manifest exclusion (so the next snapshot drops the subject), the prompt / completion log purge, and the subject response. The leaf's defence is the probe output + baseline comparison, audit-trail-recorded with methodology — not silence. The probe within noise of baseline is the evidence, not the exemption from the rest of the runbook. |
| 9 | **B** | Chapter 05's "waiting-for-refresh leaf" lists five conditions that *all* must hold — including the restricted-processing interim (chapter 01's Art. 18 pattern) during the wait and a named backstop (chapter-04 unlearn or on-demand retrain) that activates if the refresh slips past the clock. The engineer's plan covered the first three; the interim and the backstop are the audit-trail-required items that make the leaf defensible. |
| 10 | **B** | Chapter 06 enumerates a ten-step cascade. A six-day-later cross-user complaint is the diagnostic signature of a cache that was never invalidated (step 5). The plan also skipped source-document deletion with the ingest-queue tombstone (step 1), agent-memory purge (step 7), the derivative-model decision-tree walk (step 8), backup-retention disclosure (step 9), and the verification probe (step 10) run as a legitimate user — which would have caught the incompleteness before the subject did. |
| 11 | **B** | Chapter 07's "Model no-action" verification class requires: not-in-training evidence (corpus-search output), not-memorised evidence (probe + baseline), de-duplication / aggregation evidence if applicable, and analyst / DPO sign-off. The "Common failure modes" list names "A no-action decision with no probe evidence — undefended" as a finding reviewers will record. The decision-tree reasoning trace with per-question evidence references (Q1/Q2/Q3 at minimum) belongs in the record too. |

## Chapter coverage

| Chapter | Question(s) |
|---------|-------------|
| 01 — DSR engineering surface and runbooks | Q1 |
| 02 — SISA exact unlearning | Q2, Q3 |
| 03 — Approximate unlearning, influence functions, certified removal | Q4, Q5 |
| 04 — LLM unlearning — gradient ascent, task vectors, Who's Harry Potter | Q6, Q7 |
| 05 — Erasure-vs-retraining decision tree | Q8, Q9 |
| 06 — DSR against RAG and agent systems | Q10 |
| 07 — DSR audit trail | Q11 |
