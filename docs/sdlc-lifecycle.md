# SDLC lifecycle and evidence

This lightweight lifecycle aims for consistent, reviewable execution and evidence. It is a team framework, not proof of formal Level 3 certification or organizational compliance.

## 1. Intake and requirements

- Capture the user problem, stakeholders, scope, constraints, and testable acceptance criteria in a tracked issue.
- Identify data sensitivity, availability needs, compatibility, and affected roles.
- Clarify decisions that alter API behavior, persistence, security, or user-visible outcomes before implementation.
- Link relevant existing behavior and requirements; avoid copying live customer or production data into issues.

**Evidence:** issue with acceptance criteria, scope, and initial risks.

## 2. Analysis and design

- Trace responsibilities using `architecture-baseline.md`.
- Identify backend/frontend/API contract changes, validation, failure modes, and boundary cases.
- Assess security and privacy, dependencies, operational needs, and backward compatibility.
- Record non-obvious decisions and alternatives in a short decision record or issue comment; name a decision owner.

**Evidence:** affected layers and risks documented; decisions linked to the issue.

## 3. Implementation

- Make a minimal change in the owning layer and follow `.github/instructions/`.
- Keep frontend behavior and API contracts coordinated.
- Add focused regression tests and update directly related docs.
- Do not include secrets, personal data, production snapshots, or unrelated dependency churn.

**Evidence:** reviewable change, tests, and documentation in the pull request.

## 4. Verification and review

- Run backend pytest for backend behavior; run the frontend production build for frontend changes; run both for cross-stack changes.
- Review for correctness, regression, error handling, input validation, security/privacy, and scope.
- Require another qualified reviewer for material changes; require relevant domain/security review where risk warrants it.
- Resolve findings or document explicit risk acceptance by an authorized owner.
- Configure protected branches and required checks in repository settings; a workflow alone does not enforce these controls.

**Evidence:** actual CI/local results, review approvals, resolved comments, and disclosed exceptions.

## 5. Release and operation

- Before production release, the responsible team must define deployment ownership, approval, configuration/secrets, data migration, monitoring/alerting, support, and rollback.
- Use staged rollout and least-privilege credentials where the team's deployment platform supports them.
- Record release identifier, change links, approval, and rollback outcome.
- The inspected starter application has no defined production deployment/monitoring process; this framework does not invent one.

**Evidence:** release record and operational owner-provided deployment/monitoring evidence.

## 6. Learning and maintenance

- Record incidents, defects, and user feedback as tracked follow-ups.
- Revisit decisions and controls after material architecture/security changes and at least quarterly.
- Track exceptions with rationale, owner, mitigation, and review/expiry date.

**Evidence:** reviewed framework/decision records and owned follow-up actions.
