# Labs for mod-111-dpia-and-privacy-reviews (DPIAs, Privacy Reviews, and Audit-Grade Privacy Evidence)

Guided hands-on labs that pair with the chapters. Both labs produce a runnable Python module plus a pytest suite and are the pre-flight checks a privacy-engineering programme runs over the artefacts the module's exercises author.

- [Lab 01 — Regulator-Facing Bundle Manifest Linter](lab-01-bundle-manifest-linter.md) — build the linter that reads a chapter-06 bundle manifest + artefacts and emits one finding per chapter-06 "common bundle failure mode" (missing artefact class, hash drift, DPIA ↔ PET-claim parameter mismatch, DFD / retention-policy store misalignment, missing sectoral cross-tag, rubber-stamp DPO sign-off, stale bundle). Primary chapters: 06; secondary: 01, 03, 05, 07. ~90 minutes.
- [Lab 02 — Breach-Notification Clock Orchestrator](lab-02-breach-notification-clock.md) — build the router that takes an `Incident` record and returns every GDPR / HIPAA / GLBA / Reg S-P notification obligation (audience, deadline, required-content checklist, chapter citation), sorted by deadline. Primary chapters: 05, 06; secondary: 01. ~90 minutes.

Neither lab replaces an exercise — exercises author the DPIA / bundle / decision tree, these labs are the mechanical consistency and routing tools that run across them.
