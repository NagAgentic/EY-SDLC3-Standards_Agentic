# Security and privacy guardrails

These are engineering rules and recommended repository controls. They do not prove the application is secure and do not replace a threat model, security review, or organization policy.

## Application controls

- Validate IDs, query values, quantities, prices, and future mutation payloads server-side. Enforce business invariants independently of client validation.
- Keep CORS origins explicit. CORS does not authenticate or authorize callers.
- The current app has no authentication/authorization. Design access control and abuse protection before introducing writes, sensitive information, or exposure beyond a trusted local context.
- Return only fields required by the API contract. Do not expose secrets, stack traces, internal paths, or unnecessary personal data in responses/logs.
- Render untrusted API values as text; do not use `dangerouslySetInnerHTML`.
- Do not suppress exceptions or make failures look like successful empty results.
- Never commit tokens, credentials, private keys, production records, or sensitive configuration. Use team-approved secret management for runtime secrets.

## Repository and supply chain

- Use least-privilege workflow permissions; do not expose write tokens to untrusted pull request code.
- Review third-party actions and dependency changes. Pin actions to verified full commit SHAs where required by organization policy and maintain updates.
- The included Dependabot file proposes monthly dependency/action updates. It does not confirm alerts or updates are enabled.
- Enable secret scanning/push protection, Dependabot alerts, and code scanning when available and approved for the organization/repository.
- Configure branch protection, required checks, and review ownership through GitHub settings; checked-in files alone do not enforce them.
- Keep security findings actionable and report suspected vulnerabilities through the organization's approved process.

## Change review questions

1. What data is handled, where does it come from, and where does it flow?
2. What is the trust boundary and server-side validation?
3. Who may access or mutate it, and how is that enforced?
4. Could errors, logs, or rendered content expose data or internals?
5. What dependencies, secrets, workflow permissions, or operational controls change?
6. Which safeguards are verified by actual checks, and which remain manual/team-owned?
