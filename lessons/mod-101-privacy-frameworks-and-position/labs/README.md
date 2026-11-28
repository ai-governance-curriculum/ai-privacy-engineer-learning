# Labs for mod-101 — Privacy Frameworks, Laws, and the Privacy-Engineer Position

Guided, step-by-step hands-on practice for mod-101. These are distinct from the module's `exercises/` (which are written deliverables and tables) — labs give you muscle memory in code for the shapes the chapters describe.

## Labs

- [`lab-01-jurisdiction-trigger-cli.md`](lab-01-jurisdiction-trigger-cli.md) — ~90 min. Build a Python CLI that reads a one-screen use-case JSON and prints the union of privacy regimes that apply (GDPR, GDPR Art. 22, CCPA / CPRA, CPPA ADMT, US state matrix, HIPAA, FERPA, COPPA, GLBA, PIPL, PIPEDA, LGPD) with a terse per-regime reason. Covers chapters 01, 02, 04, 05, 06. Ships a pytest suite you extend.
- [`lab-02-dsr-cross-sink-audit.md`](lab-02-dsr-cross-sink-audit.md) — ~90 min. Build a Python audit tool that takes a subject ID, enumerates the AI-system sinks their data touches (app DB → object store → prompt logs → retrieval index → backups → model weights + LoRA deltas), tags each sink with the chapter-02 cost class, stubs the deletion-attestation record, and wires the output into the EU AI Act Art. 72 privacy-slice signal shape. Covers chapters 01, 02 (Art. 17), 03 (Art. 72), 05 (HIPAA access), 06 (LGPD / PIPEDA / PIPL), 07 (NIST PF / 27701). Ships a pytest suite you extend.
