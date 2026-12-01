---
name: bugfix
description: Reproduce, fix, and regression-test a defect without broadening the change.
argument-hint: Describe observed and expected behavior
---

Bug report: ${input:bug}

Trace the issue through the existing project architecture. Establish a failing or otherwise observable reproduction before changing code when practical. Make the smallest root-cause fix, add a focused regression test, and run the relevant pytest suite and/or frontend build. Report cause, changed behavior, evidence, and limitations; do not silently suppress failures.
