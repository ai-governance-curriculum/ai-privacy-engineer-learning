# Quiz 01 — Privacy Threat Modelling for AI Systems

**Scope:** every chapter of mod-102 (01–09). Twelve multiple-choice questions, each with one best answer. Pick the option that best reflects what the chapters actually teach — not the option that merely sounds correct in general privacy practice.

An answer key with per-question explanations is at the bottom; do not scroll until you have committed to an answer for every question.

---

## Q1 — What LINDDUN adds that STRIDE does not

Chapter 01 argues STRIDE under-covers privacy. Which option best captures *why* the chapter adopts LINDDUN rather than extending STRIDE?

- **A.** LINDDUN is STRIDE with the same six categories renamed; the switch is cosmetic and chosen because regulators recognise the LINDDUN vocabulary.
- **B.** Security threat modelling asks what a malicious actor could do *to* the system; privacy threat modelling asks what the system could do *to* the data subject — including harms that materialise when the system is working *exactly as designed*. STRIDE has no slots for Linkability, Identifiability, Unawareness, Non-compliance, or Detectability, and Non-repudiation carries the *inverse* sign in privacy.
- **C.** LINDDUN replaces STRIDE on AI systems; the security peer should drop STRIDE and run LINDDUN on authentication / session / network surface instead.
- **D.** STRIDE already covers Linkability and Identifiability via its Information Disclosure category; LINDDUN is only needed for Non-compliance.

## Q2 — The three-layer artifact and what it is *not*

A product team asks you for "the threat-modelling deliverable" for a new RAG assistant. Chapter 01 says the artifact has a layered shape and lists several things it is *not*. Which option best matches the chapter?

- **A.** A security architecture review signed off by the security peer, plus a legal opinion from the DPO.
- **B.** A privacy DFD (decomposition) → LINDDUN enumeration → NIST PRAM-shape prioritisation + control routing — then Privacy-by-Design engineering checkpoints as the enforcement layer. It is *not* a harm model (that's `ai-risk-engineer`), not a DPIA (mod-111 consumes this), and not a security review.
- **C.** The DPIA itself, authored to GDPR Art. 35 shape.
- **D.** The broader AI harm-model surface (misuse personas, capability-surface harms, fairness evaluation, MRM) because the privacy engineer is responsible for all of AI governance.

## Q3 — Spotting a shallow DFD

A reviewer sends you a privacy DFD for a tenant-scoped RAG customer-support assistant. The diagram shows **user → app → database → LLM provider**, with TLS labelled on each edge, and a note "retrieval corpus is per-tenant". Based on chapter 02, which option best characterises what is missing?

- **A.** Nothing — the DFD covers the four classical DFD element types (processes, data stores, data flows, external entities) and the transport control, so it is complete.
- **B.** Model weights, embeddings, prompt / completion logs, caches (KV / prefix / semantic / provider-side), telemetry, and backups / snapshots are all AI-specific sinks the DFD must enumerate explicitly rather than collapse. It is also missing trust boundaries (tenant, organisational to the model provider, jurisdictional) and per-edge labels for data classes, lawful basis, destination retention.
- **C.** Only the backups sink is missing; everything else is implicit from the "user → app → database → LLM provider" shape.
- **D.** The DFD should drop "retrieval corpus is per-tenant" because tenant partitioning is a security control and belongs in the STRIDE pass, not here.

## Q4 — What makes an edge *privacy-labelled* vs. *security-labelled*

Chapter 02 insists that a privacy DFD is distinguished by its edge labels. Which set of labels does the chapter say must appear on every edge carrying personal data?

- **A.** Protocol, port, authentication method, firewall rule.
- **B.** Data class crossing (personal / special-category / PHI / PCI / children's / inferred / pseudonymised), lawful basis where personal data is in scope, trust boundary crossed, transport control (TLS / mTLS / in-memory / TEE), and destination retention.
- **C.** Only the trust boundary crossed — transport and retention belong to the ops runbook.
- **D.** CIA triad impact (confidentiality / integrity / availability) per edge.

## Q5 — Non-repudiation is a privacy threat in the *opposite* direction

A trust-and-safety team proposes retaining every flagged prompt (including drafts cleared before submission) with the user's authenticated identity, timestamp, and the full completion, indefinitely. Based on chapter 03's reading of the LINDDUN **Non-repudiation** category for AI systems, which statement is correct?

- **A.** Non-repudiation is desirable in both security and privacy; the plan strengthens the system's audit trail and has no LINDDUN finding.
- **B.** Non-repudiation is a security property only; LINDDUN inherits it unchanged from STRIDE's R category.
- **C.** In privacy, Non-repudiation carries the *inverse* sign — the subject may want to be *able* to deny or withdraw an action, and an over-logged system prevents that. The plan is a LINDDUN N-rep threat on the abuse-review queue; controls include retention minimisation, pseudonymisation at log-write, and subject-initiated redaction / deletion.
- **D.** Non-repudiation applies only to agent tool-call traces, not to prompt logs.

## Q6 — Picking GO vs. MAESTRO (and the common pattern)

You have 2 hours with the product team before a design-review merge gate, and the surface is a new prototype RAG assistant. Chapter 04 vs. chapter 05 give a decision rule. Which option matches?

- **A.** Always pick MAESTRO for AI systems — it is the only methodology with regulator-grade rigour, and running GO on anything AI-related produces a legally unusable artifact.
- **B.** Always pick GO — MAESTRO is deprecated by the LINDDUN project and only used in academic settings.
- **C.** GO fits a time-boxed working session on an early / small surface; MAESTRO is multi-session for production / wide surface / regulator-grade rigour. The *recommended default on a new AI system* is GO first, MAESTRO on the surviving hot spots.
- **D.** Pick whichever the DPO prefers; the engineer does not have standing to choose between the two.

## Q7 — Running GO on an AI system — the pitfalls to pre-empt

Chapter 04 names several AI-specific facilitation pitfalls that routinely harm a LINDDUN GO workshop. Which option matches the chapter's warnings?

- **A.** Treat model weights as inert (they're just numbers), collapse prefix / KV / semantic / provider-side caches into "the cache", treat telemetry as metadata rather than personal data, under-invest in the tenant boundary on multi-tenant RAG, and try to resolve legitimate-interests-for-training in the room.
- **B.** Insist on running category-first (all L across elements, then all I across elements) because it produces better coverage than element-first.
- **C.** Avoid naming owners in the workshop — owner assignment is a management concern that belongs to a follow-up meeting.
- **D.** Drop the DFD at the start of the workshop and let the room enumerate elements from memory, so participants are not anchored.

## Q8 — When to stop refining a MAESTRO threat tree

Chapter 05 gives three heuristics for stopping threat-tree refinement at the right depth. Which option matches?

- **A.** Stop when the tree has exactly 10 leaves; stop when you reach five minutes of thinking time per branch; stop when the facilitator calls time.
- **B.** Stop when each leaf can be routed to a *named* control (not a family), can be *independently* scored on likelihood × impact, and can be covered by its *own* test or probe. Over-refinement — a tree with 50 leaves of which 40 are untestable — is a documented failure mode.
- **C.** Stop as soon as a leaf can be stated in one sentence; depth below that is academic.
- **D.** Never stop refining during MAESTRO — depth is the entire point of the methodology.

## Q9 — PRAM vocabulary and the inherent-vs-residual rule

A teammate proposes scoring a semantic-cache cross-tenant disclosure threat at **Low likelihood** today because "we're planning to add tenant-scoped cache keys next quarter". Chapter 06 is explicit about what likelihood measures. Which option is correct?

- **A.** The teammate is right — likelihood should factor in planned controls so the register reflects the near-future state.
- **B.** Likelihood should be scored as a *property of the system as designed and operated today*, not after planned controls. The planned control lowers the **residual** likelihood of the post-control system; inherent and residual scores are tracked as separate columns. Anchor likelihood to published attack literature and the actual state of the system, not to vibes or roadmap promises.
- **C.** PRAM does not distinguish inherent from residual risk — a single score is all that is required.
- **D.** Likelihood and impact should be collapsed into one number early so the register sorts cleanly; keeping them split is bookkeeping overhead.

## Q10 — Two routing anti-patterns to catch in review

A junior engineer's routing register routes every Identifiability threat (regardless of sink) to "add DP" and every Disclosure threat (regardless of sink) to "add redaction". Based on chapter 07, which option names the problem and the chapter's guidance?

- **A.** This is the recommended routing pattern — DP and redaction are the two universal privacy controls and the register is correct.
- **B.** The problem is persona bookkeeping: every row should also name a misuse persona and the register is incomplete without one. Once the personas are attached, the DP / redaction routings are fine.
- **C.** Both are routing anti-patterns the chapter calls out by name. DP is the right control for a specific class (training-time I/D1) — routing a prompt-log IAM problem to "add DP to training" is a category error. Redaction cannot fix a non-compliance threat, a downstream-integrator linkability threat after a traceable identifier is emitted, or a tenant-isolation bug. Match the control family to the LINDDUN category *and* the sink.
- **D.** The problem is only "everything to DP"; "everything to redaction" is defensible because redaction is a subset of DP.

## Q11 — Privacy as the default setting, encoded as code

An engineering lead proposes shipping the inference service with raw-prompt logging *on* by default, tenant-scoped retrieval queries *off* by default, and cross-session agent memory *on* by default. The proposal cites "operator ergonomics" as justification. Based on chapter 08's Privacy-by-Design Principle 2 (privacy as the default setting), which option matches the chapter's checkpoints?

- **A.** Defaults are a style-guide concern; as long as the privacy notice disclosures each behaviour, the defaults are fine.
- **B.** Chapter 08 inverts every default in the proposal: raw-prompt / completion logging must default to **off** (turning it on requires documented purpose, retention, ACL — and a config lint blocks merges that enable it without those), redaction on cache / log / evaluation sinks defaults to **on**, multi-tenant retrieval defaults to **tenant-scoped**, cross-session agent memory defaults to **off** (requires explicit consent to enable), and each sink has a default *shortest-horizon* retention. A principle that only exists in a style guide is not enforced — these defaults must be encoded as CI lints, config schema, and release gates.
- **C.** Chapter 08 agrees with the proposal on cross-session memory but inverts only the logging default; retrieval tenant-scope is a Principle 5 concern (end-to-end security), not Principle 2.
- **D.** Chapter 08 only applies to systems processing special-category data; a general-purpose assistant can ship with any defaults the operator prefers.

## Q12 — The boundary to `ai-risk-engineer` on the shared surfaces

A product team asks who owns what between `ai-privacy-engineer` (L30) and `ai-risk-engineer` (L25) on a new agent system. Chapter 09 draws the boundary on five shared surfaces. Which option matches the chapter's deferral contract?

- **A.** `ai-risk-engineer` owns everything AI-related at L25; `ai-privacy-engineer` is a subset specialisation and should defer up the ladder.
- **B.** `ai-privacy-engineer` is the DPO under GDPR Art. 37–39 and therefore owns statutory notification clocks and the regulator-facing decisions, while `ai-risk-engineer` owns engineering.
- **C.** `ai-privacy-engineer` owns the DPIA, the LINDDUN / PRAM privacy threat model, memorisation / extraction testing, DP configuration, DSR surface, and PbD checkpoints. `ai-risk-engineer` owns the broader harm model, agent / jailbreak red-team, fairness evaluation, and MRM review. Agent / RAG safety and ML-BOM are *genuinely shared* — both cover with cross-referenced registers. The two team-level failure modes to avoid are duplication and silent gaps.
- **D.** The two roles own identical surfaces; the choice between them is driven by which role-holder is available on a given sprint.

---

## Answer key

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Chapter 01's "Security threat modelling vs. privacy threat modelling" section states exactly this: STRIDE targets CIA / authority, while privacy threat modelling accounts for harms the subject experiences even when the system works as designed. The chapter enumerates the specific categories STRIDE under-covers (L / I / U / N-comp / D1) and flags that Non-repudiation inverts sign in privacy. |
| 2 | **B** | Chapter 01's "Why this matters" bullets list the artifact's components (DFD → LINDDUN enumeration → PRAM-shape risk assessment → control routing → DPIA input), and "What this is *not*" explicitly names the harm model (`ai-risk-engineer`), the DPIA (mod-111), and the security review as adjacent artifacts this module does not deliver. Chapter 08 adds the engineering-checkpoints layer. |
| 3 | **B** | Chapter 02's "nine-sink AI privacy DFD template" names training corpora, retrieval corpora, inference prompts, generated outputs, prompt / completion logs, model weights, embeddings, caches, telemetry — and the two "common failure modes" section explicitly calls out missing sinks and missing trust boundaries (tenant, organisational, jurisdictional) as the two ways an AI DFD goes shallow. The edges-and-trust-boundaries section lists the full label set. |
| 4 | **B** | Chapter 02's "Edges and trust boundaries" section specifies exactly this label set — "A privacy DFD without labelled edges is a security DFD. The labels are what make it *privacy*." CIA labelling (option D) and protocol / port (option A) are what a security DFD carries. |
| 5 | **C** | Chapter 03's Non-repudiation section explicitly flags the *inverted sign*: in security, non-repudiation is desirable (audit trails); in privacy, it is a threat — "the subject may have had an expectation that their action was unobservable or deniable". The abuse-review-queue example is drawn directly from the chapter, including the control family (retention minimisation, pseudonymisation at log-write, subject-initiated redaction / deletion). |
| 6 | **C** | Chapter 04's "When to pick GO (and when not to)" section lists the triggers for each, and names "GO first, MAESTRO on the surviving hot spots" as the recommended default for a new AI system. Chapter 05 reinforces this when it lists what makes MAESTRO worth the multi-session cost (DPIA for high-risk processing, Annex IV bundle, incident-driven rebuild). |
| 7 | **A** | Chapter 04's "Facilitation notes specific to AI systems" lists precisely these pitfalls: under-threat-modelling weights (teams who have not internalised mod-105 treat weights as inert), forgotten caches (prefix / KV / semantic / provider-side / retrieval-router), telemetry treated as metadata, under-invested tenant boundary, and the "legitimate interests for training" trap that cannot be resolved in the room (route to the DPO per chapter 09). The chapter instructs element-first (option B is the opposite) and insists on named owners at wrap (option C is the opposite). |
| 8 | **B** | Chapter 05's "Threat-tree refinement discipline" names the three heuristics exactly — named control, independent score, independent test — and warns that "A tree with 50 leaves where 40 are untestable is worse than a tree with 15 leaves where each is actionable". |
| 9 | **B** | Chapter 06's "Likelihood: what to count, what to ignore" section says "Treat likelihood as a property of the system *as designed and operated today*, not after planned controls" and tells you to keep inherent and residual scores as separate columns. The "defensible scoring scheme" section also tells you to keep likelihood and impact axes split until routing (option D is the opposite), and the "Residual risk and acceptance" section (option C is the opposite) separates the two. |
| 10 | **C** | Chapter 07's "Two routing anti-patterns" section names both failure modes verbatim — routing everything to DP is a category error for prompt-log IAM problems; redaction is partial and cannot fix non-compliance, post-emission downstream linkability, or tenant-isolation bugs. The chapter instructs matching the control family to the LINDDUN category *and* the sink. |
| 11 | **B** | Chapter 08's Principle 2 section spells out each default: P2-A (default-off raw-prompt / completion logging, enforced as config lint), P2-B (default-on redaction at ingest to logs / caches / evaluation samples), P2-C (default-on tenant-scoped retrieval), P2-D (default-off cross-session agent memory, requires explicit consent to enable), P2-E (default-short retention). The chapter's "Review pattern" line is explicit: "A principle that only exists in a style guide is not enforced" — defaults must be encoded as CI lints, config schema, and release gates. |
| 12 | **C** | Chapter 09's "A sentence you should be able to say in a review" paragraph is this exact division. The "shared surfaces" section lists memorisation / extraction (you lead, peer is baseline fallback), agent / RAG safety (both cover with cross-references), supply chain + ML-BOM (one ML-BOM, two lenses), DPIA / Annex IV (your artifact; peer is contributor), model + dataset cards (one card, two sign-offs). The "two team-level failure modes" are duplication and silent gaps. Option B is wrong because chapter 09 — like mod-101 chapter 08 — explicitly notes this role is *not* the DPO. |
