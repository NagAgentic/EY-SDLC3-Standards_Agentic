---
name: secure-change
description: Apply defensive security and privacy checks to changes in the Reliance Digital Store Operations application.
---

# Secure change

1. Identify data handled, source, trust boundary, storage/logging, and consumers.
2. Validate input and business invariants on the backend; do not rely on UI controls.
3. Check authorization needs before adding writes, sensitive data, or non-local exposure. CORS is not authentication.
4. Keep secrets and personal/production data out of source, tests, logs, and errors. Use approved secret management where needed.
5. Render untrusted content as text and return only contract-required fields.
6. Review error handling and dependencies; state what automated tools actually ran.
7. Document residual risk and a mitigation owner. Limit security tests to authorized code.
