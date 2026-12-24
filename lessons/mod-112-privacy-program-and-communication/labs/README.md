# Labs for mod-112-privacy-program-and-communication (Cross-Functional AI Privacy Program and Communication)

Long-form hands-on labs for this module. Each lab is self-contained, step-by-step, and produces a runnable Python artefact plus a committed pytest suite. The labs are guided practice; the exercises in `../exercises/` produce the authored artefacts the labs mechanically check.

- [Lab 01 — Decision-Log and Sign-Off-RACI Linter](lab-01-decision-log-and-raci-linter.md) — chapters 01, 02, 04, 08. Build a linter that catches the chapter-01 decision-log failures (rejected options not recorded, prose-not-path evidence, un-attributed partner input), the chapter-04 minute-discipline failures (append-only violations, softened DPO disagreement), and the chapter-08 escalation-destination failures. ~90 minutes.
- [Lab 02 — AI-Incident Scoping-Note and After-Action Scaffolder](lab-02-ai-incident-scoping-scaffolder.md) — chapter 05 (secondary: 02, 03, 06, 08). Build a scaffolder that turns a minimal signal into a chapter-05 Phase-1 scoping note with the right AI-specific triage questions and plausible notification clocks, plus a Phase-5 after-action draft with the four LINDDUN / eval-suite / DPIA / card feedback slots pre-populated per signal kind. ~90 minutes.

Each lab includes a prerequisites section, numbered steps with runnable commands, expected outputs, a pytest suite, a Step-N extension prompt, and a five-point checkpoint.
