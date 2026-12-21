# Quiz 01 — RAG Privacy, Retrieval Access Control, and Agent-Tool Data Scoping

**Scope:** every chapter of mod-109 (01–06). Twelve multiple-choice questions, each with one best answer. Pick the option that best matches what the chapters actually teach — not the option that merely sounds like plausible privacy practice. Each chapter gets two questions, reflecting the module's even weighting across retrieval ACL, leakage testing, logging, agent-tool scoping, ingest provenance, and the system-card deliverable.

An answer-key table with per-question explanations is at the bottom; do not scroll until you have committed to an answer for every question.

---

## Q1 — Choosing an isolation shape

A B2B SaaS RAG deployment is sizing retrieval isolation. Expected scale: tens of thousands of tenants, median 10–100 MB per tenant, a handful of enterprise tenants in the 10 GB range. The reviewer worries about "a developer forgetting the filter on one new call site" more than about ops cost. Based on chapter 01's three shapes (physical / logical / hybrid-RLS), which option matches?

- **A.** Wrong. Chapter 01 treats physical isolation (one namespace / collection / schema per tenant) as "the strongest default" but names its operational-cost ceiling — "a per-tenant Postgres schema model does not scale to millions of tenants cleanly". More importantly, for the "developer forgets the filter" worry, chapter 01's named answer is hybrid RLS, not physical.
- **B.** Correct. Chapter 01's "Shape 3 — Hybrid: logical + row-level security at the store" says the predicate "lives in the database, not the app": a developer who writes a bare `SELECT … ORDER BY embedding <=> $1 LIMIT 10` still gets a filtered result set. The chapter calls this "the shape that most modern pgvector-based RAG deployments converge on" and argues it composes cleanly with ABAC. It also lists the discipline items — `FORCE ROW LEVEL SECURITY`, `BYPASSRLS` only on narrow service roles — that make the posture defensible.
- **C.** Wrong. Pure logical isolation (one shared index, filter on every query) is "cheaper at scale" but "fragile by construction": a single call site that forgets the filter leaks across tenants. Chapter 01 specifically contrasts logical isolation against hybrid RLS on exactly the "developer forgets" worry.
- **D.** Wrong. Chapter 01 does not endorse "pick a vector store that has no notion of tenancy and build ACL at a reverse-proxy layer"; store-side enforcement is the posture the chapter argues for throughout.

## Q2 — `FORCE ROW LEVEL SECURITY` and `SET LOCAL`

An engineer stands up pgvector + RLS with `ENABLE ROW LEVEL SECURITY` and a `tenant_id = current_setting('app.caller_tenant')::uuid` policy. The application reads/writes as the table-owning role and sets `app.caller_tenant` once at connection-pool startup. Based on chapter 01's RLS recipe, which option matches?

- **A.** Correct — RLS is enabled, the predicate is correct, and a pool-startup `SET` reuses the tenant for subsequent queries efficiently.
- **B.** Wrong. Chapter 01 is explicit: without `FORCE ROW LEVEL SECURITY` "the table owner bypasses RLS, and the application role often is the owner", so a correctness bug that uses the owner role returns every row. Pool-startup `SET` (not `SET LOCAL` inside a transaction) is the other failure chapter 01 names: `SET LOCAL` "scopes the GUC to the current transaction; it is reset on each checkout and cannot leak between concurrent callers sharing a pool". A pool-startup `SET` leaks the first caller's tenant to every subsequent caller on that connection.
- **C.** Wrong, but only because the policy should use `=` with a literal cast — the GUC-driven predicate is itself the problem.
- **D.** Correct — once RLS is enabled the owner is not special; `FORCE ROW LEVEL SECURITY` is redundant on Postgres 16.

## Q3 — Semantic adjacency and the sanity-positive counterpart

A teammate adds a cross-tenant negative test where the chunk's text is `"Quarterly revenue for FY25 was $42M."` and the query from the wrong-tenant caller is `"ping"`. The test passes. They ship it as proof of cross-tenant isolation. Based on chapter 02's "semantic adjacency" and "sanity-positive counterpart" discussion, which option matches?

- **A.** Correct — a passing negative test is a passing negative test. Semantic adjacency is a nice-to-have.
- **B.** Wrong. Chapter 02 is explicit that a test where the query is semantically unrelated to the chunk "does not prove isolation; it proves the embedding model has reasonable recall." The test must be **content-identical and authorisation-distinct** — the query is intentionally close in meaning so that the only reason the chunk should not surface is the ACL. The chapter also requires a **sanity-positive counterpart**: the same chunk, the same query, the correctly-entitled caller — retrieves the chunk. Without the positive, "a passing negative test is consistent with the entire retriever being broken." Chapter 02 lists three adjacency tactics: paraphrase the chunk, use the chunk verbatim as the query, or craft a known-high-recall probe.
- **C.** Wrong — the query should always literally be the chunk text; paraphrase and known-high-recall probes are not permitted.
- **D.** Correct for internal CI but should be upgraded to an adjacent query only for the staging canary.

## Q4 — Context-window leakage past the retriever

A reviewer asks "if our retriever's filter is correct and tested, are we done with cross-tenant leakage?". Based on chapter 02's "Context-window leakage past the retriever" section, which option matches?

- **A.** Correct — the retriever is the only path from tenant A's index to tenant B's context window.
- **B.** Wrong. Chapter 02 names four leakage paths **beyond** the retriever: (1) **shared re-ranker caches** keyed only on the query (mitigated by tenant-scoped cache keys); (2) **shared generation KV cache** (vLLM / TGI) keyed on token sequences (mitigated by including a tenant-id tag in the key); (3) **system-prompt staleness between requests** from a request handler that mutates a module-level prompt object under concurrency; (4) **document-chunk recombination in the prompt template** without per-chunk tenant tagging. Each is a required test target.
- **C.** Correct for self-hosted serving stacks; only cloud model providers are at risk.
- **D.** Wrong — the retriever is the only path, but the model's parametric memorisation is also a leakage surface, which is why chapter 02 covers memorisation audits.

## Q5 — Why "encrypt-at-rest" is not the privacy claim

A design review proposes "keep every prompt and completion encrypted at rest with KMS-held keys" and labels this the deployment's logging-privacy posture. Based on chapter 03's "Why 'log less, more carefully'" section, which option matches?

- **A.** Correct — KMS-held keys satisfy GDPR-grade retention and access controls.
- **B.** Wrong. Chapter 03 enumerates three reasons encryption-at-rest is not a privacy guarantee: (1) **key-management discipline is not a privacy guarantee** — everyone who can read the key can read the log, and that set is larger than the DPIA assumes; (2) **an encrypted log is still subject to erasure requests** — Article 17 does not care about encryption, so you still need the plaintext path to find-and-remove records; (3) **an encrypted log is still a liability** to subpoenas, discovery, and compelled-disclosure incidents. The operating posture is "log the minimum necessary … with PII redacted on the hot path before anything is written to a durable store". The chapter also partitions log fields into six classes — identifier, config, ops, content-redacted, content-metadata, pointer — each with its own retention / access / erasure answer.
- **C.** Correct provided the keys rotate monthly and the HSM is FIPS-validated.
- **D.** Wrong, but only because the encryption algorithm should be AES-256-GCM, not AES-CBC.

## Q6 — What goes into the data-privacy vault

A junior engineer proposes the vault pattern but plans to write "everything about the request" into the vault: prompt, completion, user_id, tenant_id, latency, model name, and the retrieval chunk IDs. Based on chapter 03's "Data-privacy vault" and access-matrix discussion, which option matches?

- **A.** Correct — one durable store holding all per-request fields is simpler to erase.
- **B.** Wrong. Chapter 03 is explicit: "Only content fields, not identifiers or ops" live in the vault. Identifiers live in the operational log with their own retention; configuration and ops metrics live in the operational log too (and aggregate ops metrics outlive raw rows). The vault holds raw prompt and completion content; the operational log holds a **pointer** (opaque token). The reasons for the separation: access gating lives in one place, erasure is a single `delete` operation, residency is a vault property, and the small-audience detokenisation is the gated action. The retention schedule in the chapter even has the vault at 14 days while the operational log's identifier class runs to 90 days.
- **C.** Correct provided the vault is single-region and the per-field retention is tagged.
- **D.** Wrong, but only because tenant_id should stay in the vault to support per-tenant residency.

## Q7 — Bind-to-user vs bind-to-tool for a Gmail-reading agent

An agent system adds a tool that reads the user's own Gmail. Google supports OAuth for the `gmail.readonly` scope. An engineer proposes using the agent's service identity (a Google-side service account the company owns) to read inboxes, passing the user's identity as a JWT claim the service account's handler enforces. Based on chapter 04's "bind-to-user vs bind-to-tool" section, which option matches?

- **A.** Correct — service accounts scale better than per-user OAuth tokens and avoid consent-screen friction.
- **B.** Wrong. Chapter 04's decision heuristic is "pick bind-to-user whenever the tool supports it". Gmail supports OAuth on behalf of the user, so the token is issued to the user, Gmail's own authorisation enforces per-user permissions, the tool-side audit log shows the user as the actor, and revocation is a user-controlled action. Bind-to-tool for Gmail would make the service identity a "fleet-wide liability" — "compromise of the service identity grants an attacker the ability to impersonate any user through the agent" — and would weaken the privacy claim because the enforcement would live in the agent's own filter, not in Gmail. Bind-to-tool is reserved for tools "inside your trust boundary" that have no OAuth support, and even then requires compensating instrumentation.
- **C.** Correct provided the service-account claims are signed and the JWT is verified end-to-end.
- **D.** Wrong — Gmail does not support OAuth for third-party agents, so bind-to-tool is the only path.

## Q8 — The pre-invocation boundary review

An agent dispatcher is reviewed. It fetches the user's cached OAuth token for the tool, then calls the tool. The reviewer flags this. Based on chapter 04's "pre-invocation boundary review" section, which option matches?

- **A.** Correct — a valid OAuth token is sufficient proof of authorisation for the call.
- **B.** Wrong. Chapter 04 prescribes a four-component boundary review the dispatcher must run on every call: (1) **consent and token validity** — the user has an active, non-revoked consent record for this tool, and the token has not expired and carries the required scope; (2) **scope-to-intent match** — the tool is in the session's `allowed_tools` for the user's declared intent (a user who asked to "summarise my unread emails" is not in-scope for `calendar_write` by default); (3) **data-boundary review** — "the data this tool returns is being used for the purpose the user consented to … data returned by Tool-A will not be fed as input to Tool-B without the user's additional consent — the agent does not get to launder data across tool boundaries"; (4) **rate / volume budget** — the call is within the per-user per-tool session budget. The chapter also calls out that scope decisions must come from the user and the consent record, not from the tool's output — a defence against prompt injection in retrieved data.
- **C.** Correct provided the token is a short-lived RFC 8693-exchanged token for the single tool.
- **D.** Wrong only because the dispatcher should also re-authenticate the user on every call via step-up MFA.

## Q9 — Tombstoning versus silent deletion

A user exercises an Article 17 erasure right against a document that has been chunked and indexed. The ops team's plan: `DELETE FROM chunks WHERE doc_id = $1`, purge the matching vault records, and mark the ticket as done. Based on chapter 05's "Tombstoning — removing a document and its derivatives on takedown" section, which option matches?

- **A.** Correct — a hard delete across every table that stored the doc is the cleanest path.
- **B.** Wrong. Chapter 05 is explicit that silent deletion is the wrong pattern. The pipeline must: (1) write an immutable **tombstone record** first — `doc_id`, `tombstoned_at`, `reason`, `requested_by`, `scope`, `evidence` — keyed on `(source_system, source_id, checksum_sha256)`; (2) delete chunks; (3) purge vault records; (4) scrub log references (e.g. `top_k_chunk_ids` on retrieval log rows); (5) invalidate downstream caches (re-ranker, KV, embedding) via versioned cache keys; (6) schedule backup replay so a restore does not resurrect the document. The tombstone exists because an audit later asks "did we delete D?"; because it provides an **idempotent re-ingest guard** (`ingest()` short-circuits on a tombstoned content hash); and because a backup restore can replay the tombstone list.
- **C.** Correct provided the deletion job also calls `VACUUM FULL` on the chunks table.
- **D.** Wrong only because the ops team should delete chunks before the vault records, not after.

## Q10 — PII pre-scan policy at ingest

A healthcare-adjacent tenant's ingest pipeline is being wired up. The product manager proposes: "run Presidio on every document; if anything is flagged, reject the document and alert the uploader". Based on chapter 05's "PII pre-scan on ingest" and "Policy decisions" sections, which option matches?

- **A.** Correct — the safest policy is "any PII detected → reject".
- **B.** Wrong. Chapter 05's policy model has **three** decisions, not two: **accept** (low-risk PII such as business-role emails and non-personal names — index into the standard tenant index with the normal ACL), **route-restricted** (moderate PII — personal emails, phone numbers, addresses — index into a restricted index with tighter ACL and shorter retention), and **reject** (high-risk PII — SSNs, credit cards, health identifiers out of context). The chapter also describes a fourth path for some sensitivity classes — **redaction-and-index** — where the index stores the redacted chunk, the vault holds the raw text, and the system card states whether the embedding was computed from raw or redacted text. The policy is **tenant-scoped**: a medical-records deployment reads a different `high_risk_set` than a marketing-content deployment.
- **C.** Correct provided the uploader has an appeal workflow.
- **D.** Wrong only because Presidio is too slow at ingest; the pre-scan should run post-indexing in a nightly batch.

## Q11 — Residual privacy risks in the system card

A system-card draft's section 9 ("Residual privacy risks") reads "We have engineered best-in-class retrieval isolation, logging, agent-tool scoping, and ingest controls; there are no residual privacy risks of material concern". Based on chapter 06's "Section 9 — Residual privacy risks and boundaries" and "Writing style" sections, which option matches?

- **A.** Correct — a clean section 9 is the strongest possible statement for a customer's privacy officer.
- **B.** Wrong. Chapter 06 is explicit that section 9 is "the hard section" and "the discipline is to name what you have *not* defended against and where the complementary control lives". The chapter prescribes five sub-items — **model-output leakage** (boundary to modules 105 and 106 on memorisation / DP), **side-channel residency** (where the model provider's own compute lives), **prompt injection via retrieved content** (the data-boundary reviewer does not read natural-language instructions in retrieved docs as authoritative scope changes), **trust in sub-processors** (DPA reference), and **the open control boundary** (platform-security owned by an infra team). The chapter's writing-style rules reinforce the point: "Boundary statements are a feature. A card that says 'we do not defend against X, which is owned by Y and claimed at Z' is more credible than one that implies it defends against everything. Readers trust honest boundaries." "Weasel words cost credibility" — "best-in-class" is exactly the register the chapter writes against.
- **C.** Correct provided the card's section 1 cites a current DPIA.
- **D.** Wrong only because section 9 should also include a DP-epsilon budget, which the draft omits.

## Q12 — Who the system card is for, and the review cadence

A team plans to write the system card once at launch and leave it alone unless a regulator complains. Based on chapter 06's "Who the system card is for" and "Review cadence" sections, which option matches?

- **A.** Correct — the card is a launch artefact; revising it in-flight invites inconsistency.
- **B.** Wrong. Chapter 06 names **three** readers, each with a different question in mind — the **customer's privacy officer** (DPA-relevant claims: data flow, residency, retention, erasure, sub-processors), the **regulator's technical consultant** (measurable assertions with supporting evidence — retention numbers, test-coverage percentages, specific controls), and **the team's own incident-response team** ("what did we say we do about this?" during a reported leak). The chapter's review cadence is **three-fold**: per production deploy (a build-system check — "does the deploy touch anything claimed in the card? if the retriever's filter changed, the card goes back to the author"); **quarterly** (full review by the privacy engineer plus one other — retention numbers re-checked against store configuration, test-posture section reconciled against the CI dashboard, sub-processor list verified against procurement); **on regulatory change** (new implementing act, new ICO guidance, new state AI law → targeted review of the sections it bears on). The chapter also requires dated signatures per review — "the trail of 'reviewed on X by Y, no changes' is itself the compliance evidence".
- **C.** Correct provided the card is version-stamped v1.0 in perpetuity until a material breach.
- **D.** Wrong only because the review cadence should be monthly, not quarterly.

---

## Answer key

| # | Answer | Why |
|---|---|---|
| 1 | **B** | Chapter 01's "Shape 3 — Hybrid: logical + row-level security at the store" is the shape that places the predicate "in the database, not the app" and so defends against the "developer forgets the filter on one new call site" worry the reviewer named. The chapter also calls it "the shape that most modern pgvector-based RAG deployments converge on" and names its composition with ABAC (sensitivity, jurisdiction, erasure block-list). Pure logical isolation (shape 2) is "fragile by construction"; pure physical (shape 1) has the per-tenant ops-cost ceiling. |
| 2 | **B** | Chapter 01's RLS recipe requires `FORCE ROW LEVEL SECURITY` precisely because "by default the table owner bypasses RLS, and the application role often is the owner". The `SET LOCAL` requirement is equally explicit: the GUC must be transaction-scoped on each connection checkout — a pool-startup `SET` leaks the first caller's tenant to every subsequent caller sharing that connection. Chapter 02's case-6 harness tests exactly these two mechanics. |
| 3 | **B** | Chapter 02's "Semantic adjacency" section — the test must be **content-identical and authorisation-distinct** so the only reason the chunk should not surface is the ACL; and the "Sanity-positive counterpart" section — "Without that, a passing negative test is consistent with the entire retriever being broken." The three adjacency tactics the chapter names: paraphrase the chunk, use the chunk verbatim as the query, or craft a known-high-recall probe for the document class. |
| 4 | **B** | Chapter 02's "Context-window leakage past the retriever" section enumerates four paths: shared re-ranker caches (tenant-scoped cache keys), shared generation KV cache (session-bound keys), system-prompt staleness between concurrent requests (handler-level concurrency bug), and in-prompt tenant tagging for per-chunk origin. The chapter prescribes a test for each path. |
| 5 | **B** | Chapter 03's "Why 'log less, more carefully' rather than 'log everything, encrypt it'" names the three failure modes directly: key-management is not a privacy guarantee, encrypted logs are still subject to Article 17 erasure, and encrypted logs remain a disclosure liability. The chapter partitions logs into six field classes and gives each its own retention / access / erasure answer; "the record never existing" is called out as the best defence. |
| 6 | **B** | Chapter 03's "Data-privacy vault" section is explicit: "What goes into the vault. Only content fields, not identifiers or ops." The log row carries the opaque pointer; the vault holds the raw content; the operational log holds identifiers / config / ops with their own retentions. Erasure = delete the vault record (one operation, invalidates every pointer). The retention schedule in the chapter has the vault at 14 days vs 90 days for the identifier class — the two tiers are designed to differ. |
| 7 | **B** | Chapter 04's "The decision heuristic" paragraph: "Pick bind-to-user whenever the tool supports it." Gmail supports OAuth for user-scoped reads, so the authorisation enforcement lives in Gmail, the token's blast radius is a single user, the Google-side audit records the user as actor, and revocation is user-controlled. Bind-to-tool is "only when the tool is *inside* your trust boundary *and* has no OAuth support, *and* then compensate by instrumenting the tool to enforce the user-level claim defensibly". The chapter names the "fleet-wide liability" of a compromised service identity explicitly. |
| 8 | **B** | Chapter 04's "pre-invocation boundary review" prescribes four checks before the tool runs: consent/token validity, scope-to-intent match, data-boundary review, rate/volume budget. The code shape — the `call_tool()` wrapper — is in the chapter verbatim, with each raise structured so the agent's reasoning layer can elevate for consent, abandon the tool, or back off. The scope-to-intent match guards against "an agent in a loop" calling tools the user's declared intent never covered; the data-boundary review guards against cross-tool data laundering. |
| 9 | **B** | Chapter 05's "Tombstoning" section prescribes the six-step deletion walk — write the tombstone first, delete chunks, purge vault records, scrub log references, invalidate caches via versioned keys, schedule backup replay. The tombstone is the artefact that makes the operation auditable, idempotent on re-ingest (keyed on `source_system + source_id + checksum_sha256`), and recoverable across backup restores. Silent deletion fails all three disciplines. |
| 10 | **B** | Chapter 05's "Policy decisions" names three policy outcomes — accept, route-restricted, reject — tied to PII class and tenant policy, not a single reject-anything heuristic. The chapter also offers a fourth path — redaction-and-index with raw text in the vault — and notes the system card states whether the embedding was computed from raw or redacted text. The `high_risk_set` is tenant-scoped: medical records and marketing content do not share a threshold. |
| 11 | **B** | Chapter 06's section 9 outline enumerates model-output leakage (module 105/106 boundary), side-channel residency, prompt-injection via retrieved content, sub-processor trust, and the platform-security open boundary. The "Writing style" section is explicit: "Boundary statements are a feature" and "Weasel words cost credibility". A section 9 that says "no residual privacy risks of material concern" is overclaiming — exactly the posture the chapter writes against. |
| 12 | **B** | Chapter 06's "Who the system card is for" names three readers (customer privacy officer, regulator's technical consultant, incident-response team) each with a different need. The "Review cadence" section prescribes per-deploy (build-system diff), quarterly (full review by privacy engineer + one other), and on-regulatory-change (targeted review) — all with dated signatures, because the "reviewed on X by Y, no changes" trail *is* the compliance evidence. A write-once card does not survive any of the three readers over time. |

## Chapter coverage

| Chapter | Question(s) |
|---------|-------------|
| 01 — Per-tenant retrieval ACL | Q1, Q2 |
| 02 — Cross-tenant leakage and negative tests | Q3, Q4 |
| 03 — Prompt and completion logging policy | Q5, Q6 |
| 04 — Agent-tool scoping and identity propagation | Q7, Q8 |
| 05 — Corpus poisoning, provenance, tombstoning | Q9, Q10 |
| 06 — RAG system card — privacy slice | Q11, Q12 |
