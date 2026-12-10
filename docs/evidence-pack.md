# Codex Evidence Pack

**Project** · Build Factory Intelligence 360 / BESS Dispatch Lab  
**Recorded build** · 2026-12-10 UTC  
**Workshop date and submission deadline** · Awaiting entrant details  
**Model** · GPT-6 (Codex agent identity in this session). User-facing model selection and reasoning-effort preset were not exposed in this session.  
**Additional model sessions** · None used during the recorded build.

The organizer supplied the first and last lifecycle names. The intermediate names below describe completed work and should be matched to the official rubric before submission.

| Stage | Codex work performed | Verifiable evidence |
|---|---|---|
| Understand | Turned the BESS topic into a day-ahead dispatch problem involving a peak already registered by the utility and a possible evening overrun. | README problem statement. Real operator validation is pending. |
| Define | Set acceptance criteria for no battery export, inverter power, reserve, terminal SOC, and marginal demand charges. | `AGENTS.md`, `docs/model.md`, feasibility test. |
| Design | Chose a baseline, cap-constrained state-of-charge search, and a fixed-schedule replay. Defined CSV inputs and a dashboard with an auditable dispatch table. | `docs/model.md`, `sample.csv`, README demo. |
| Build | Implemented the dispatch engine, browser dashboard, CSV import/export, responsive chart, and production overrun control. | `engine.js`, `index.html`, `app.js`, `styles.css`, initial commits. |
| Validate | Tested six engine cases with Node. Exercised forecast, replay, CSV input and export, disabled inverter, reserve validation, and three viewport sizes in Chromium over HTTP. | `test/engine.test.js`, validation record below. |
| Refine | Diagnosed mobile overflow at 360 px, changed the grid minimum width, reran Chromium checks with the dispatch table expanded. | CSS change and final verification commit. |
| Release | Prepared a runnable static archive, a project handoff preserving Git history, a judge demo script, and a verified cloud preview. | `README.md`, `docs/submission.md`, archive checks. Public GitHub publishing is pending. |
| Automate | Added a GitHub Actions job that runs engine checks and packages the app on pushes and pull requests. | `.github/workflows/check.yml`. Equivalent commands ran locally. A hosted Actions run requires publishing. |

## Capability and effort record

One Codex session used workspace and shell tools for implementation, Git for incremental checkpoints, the Cloud Runtime skill to verify preview support, Node for deterministic regression checks, and Chromium via Playwright for browser interactions and responsive checks. The hardest reasoning work was the tariff and dispatch model, especially keeping the forecast cost comparison fair with equal beginning and ending SOC. Deterministic tests did the numerical checking. The narrower UI and packaging steps used direct tool verification. No reasoning preset changes were recorded.

## Validation record

- `node --test` passed six cases covering forecast constraints and cost, zero inverter, high-wear economics, the 20% overrun, replay clipping, and CSV validation.
- Chromium passed the HTTP smoke check at 360, 768, and 1440 px. The check exercised forecast, replay, CSV import and export, input validation, and the mobile grid correction. The managed Chromium browser blocked direct `file:` navigation, so the offline double-click path still needs a Windows browser check.
- The demo uses 24 synthetic hourly observations. The calculations and uncertainty replay are reproducible. Factory outcomes, direct meter-bill reconciliation, and workshop submission eligibility remain unverified.

Record additional sessions as they happen with date, stage, model or preset as displayed, task, decision, verification, and commit or capture. Use actual settings and primary evidence where available.
