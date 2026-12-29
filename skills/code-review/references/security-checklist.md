# Security Checklist

## Authentication and authorization

- [ ] Every new endpoint/handler/RPC checks authentication **and** object-level authorization (can user A access resource belonging to user B?).
- [ ] No reliance on client-supplied identity/role/tenant IDs without server-side validation.
- [ ] Admin/internal routes gated separately; default-deny rather than ad-hoc checks.
- [ ] Session/token handling: expiry, revocation, rotation, secure cookie flags (`HttpOnly`, `Secure`, `SameSite`), no tokens in URLs/logs.
- [ ] CSRF protection for cookie-authenticated state-changing routes; CORS restricted to expected origins (no credentialed `*`).
- [ ] Password/secret comparison uses constant-time functions; hashing uses a modern KDF (bcrypt/scrypt/argon2).

## Injection and input handling

- [ ] SQL/NoSQL queries parameterized or built through ORM-safe APIs; no string concatenation with input.
- [ ] Shell commands avoid user input; if unavoidable, use argv-array APIs (no shell interpolation).
- [ ] Template rendering escapes by default; no unsafe HTML injection (`innerHTML`, `|safe`, `dangerouslySetInnerHTML`) with user data.
- [ ] Path handling: user input cannot traverse (`../`), absolute-path or symlink tricks; file uploads validated (type, size, name, storage location).
- [ ] SSRF: user-supplied URLs/hosts restricted (allowlist, block link-local/metadata `169.254.169.254`, private ranges) and egress-controlled.
- [ ] Deserialization (pickle, Java, YAML `safe_load`, JSON with type coercion) only from trusted sources.
- [ ] LDAP/XPath/header/log injection considered where relevant; redirects validated (open redirect).
- [ ] XXE disabled for XML parsers.

## Secrets and sensitive data

- [ ] No hardcoded credentials, tokens, private keys, or connection strings with passwords.
- [ ] Secrets from secret manager/env, not committed `.env` or CI logs; no secret logging/error dumps.
- [ ] PII handling: minimization, masking in logs, retention, access control; encryption at rest/in transit where required.
- [ ] Cryptography: standard libraries, current algorithms/modes/kdf, no custom crypto, random from CSPRNG, proper nonce/IV handling.
- [ ] Error messages don't leak stack traces/internal details to untrusted clients.

## Dependencies and supply chain

- [ ] New dependencies: necessary, maintained, reputable, pinned by lockfile; check for known CVEs and typosquatting.
- [ ] Install scripts / postinstall behavior reviewed for unfamiliar packages.
- [ ] Third-party actions/images pinned to immutable versions or digests.
- [ ] CI workflows: least-privilege tokens, no untrusted code with secrets (`pull_request_target` risks), no script injection from event fields.

## Cloud, infrastructure, and IAM

- [ ] New IAM policies scoped to specific actions/resources (no wildcard `*`); trust policies restrict principals/conditions.
- [ ] Storage buckets/volumes not made public; encryption and access logging where required.
- [ ] Security groups/firewall rules don't open admin ports to the world; private services not exposed via misconfigured ingress.
- [ ] Container security contexts: non-root, no privileged mode, read-only filesystem where possible, dropped capabilities.
- [ ] Infrastructure changes (`terraform`/K8s) reviewed for destructive replacements, IAM escalation, and public exposure.

## Logging and monitoring

- [ ] Security-relevant events logged (auth failures, permission denials, admin actions) without secrets/tokens.
- [ ] Rate limiting/abuse controls on auth and expensive endpoints.
- [ ] No debug backdoors, test accounts, or feature flags that bypass auth left enabled.

## Reporting findings

- State the **precondition** and **attack path** ("An authenticated user can read any tenant's invoices by changing `tenant_id` in `GET /invoices?tenant_id=...` because the handler trusts the query parameter at `api/invoices.go:88`").
- Give severity based on exploitability and impact (data exposure, account takeover, RCE, privilege escalation, DoS).
- Suggest the concrete fix (authorize against server-side user context, parameterize query, restrict egress, etc.).
- Never include real credentials or exploit data in the review output — reference file/line and redact values.
- Prefer verified findings; clearly label hypotheses that need confirmation.
