---
applyTo: "**"
---

# Security instructions

- Do not commit credentials, private keys, tokens, customer records, or production data. Use approved secret storage if a feature requires secrets.
- CORS is not access control. Keep origins explicit; do not introduce wildcard origins or enable credentialed cross-origin requests without a reviewed need.
- Validate and constrain input at the backend boundary. Never rely on client-side validation for security or business invariants.
- Do not expose stack traces, internal paths, secrets, or unnecessary personal data in API responses, logs, or user-facing errors.
- Do not use unsafe HTML rendering for API-provided content. Avoid adding dependencies without a clear need and maintenance/security review.
- The application baseline has no authentication or authorization. Before adding write operations, sensitive data, or non-local access, define identity, authorization, abuse protection, audit, and failure handling.
- Do not claim automated scanners, secret scanning, dependency alerts, or code scanning are enabled unless repository settings and successful runs verify that.
- Report suspected vulnerabilities responsibly; do not exploit live or third-party systems. Limit security validation to authorized code and safe tests.
