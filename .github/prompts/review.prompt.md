---
name: review
description: Review a proposed change for correctness, regression risk, architecture, testing, and defensive security.
---

Review the current change against its requirements and `.github/copilot-instructions.md`.

Prioritize concrete defects and regressions with file/line evidence. Check API contracts, validation, error handling, frontend failure states, tests, docs, secrets, and unsafe rendering. Separate confirmed findings from suggestions; state what you did not inspect. Do not change files unless asked.
