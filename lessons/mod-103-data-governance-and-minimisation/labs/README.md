# Labs for mod-103-data-governance-and-minimisation (Data Governance and Minimisation for AI (Training, Retrieval, Inference))

Guided, step-by-step hands-on labs. Each ships with a runnable Python CLI + pytest suite. Labs are pre-flight tools you reach for repeatedly across projects — distinct from the module's `exercises/`, which produce the signed artifacts a DPIA consumes.

- [Lab 01 — Governance Bundle Linter (Datasheet × ML-BOM × Propagation)](./lab-01-governance-bundle-linter.md) · ~90 min · chapters 02, 03, 04, 05, 07 · the cross-artifact consistency check you run across a dataset `datasheet.yaml`, a CycloneDX ML-BOM slice, and a job-manifest before the DPO review the mod-111 DPIA depends on.
- [Lab 02 — Synthetic-Data Audit Metrics Harness](./lab-02-synthetic-data-audit-metrics.md) · ~90 min · chapter 06 · the four chapter-06 privacy metrics (exact-row match, DCR / NNDR, distance-based MIA, attribute-inference AUC) computed on a controlled real / synthetic pair so you internalise which metric fires on which failure mode before running it on a real corpus in exercise 05.
