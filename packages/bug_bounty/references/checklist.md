# Bug Bounty Testing Checklist

Use this checklist only on assets the program explicitly puts in scope. Record the account, role, request, response difference, and proof for each tested hypothesis.

## Mapping

- [ ] Authentication, registration, password reset, and session flows
- [ ] Roles, permissions, tenants, and ownership boundaries
- [ ] Endpoints, parameters, identifiers, and hidden or legacy routes found in scope
- [ ] File upload, download, import, export, and preview features
- [ ] Payments, credits, coupons, refunds, and other business-critical actions
- [ ] Third-party integrations, webhooks, and callback URLs

## Access control

- [ ] Horizontal access between two test accounts with the same role
- [ ] Vertical access from a low-privilege test account to higher-privilege functions
- [ ] Object identifiers changed only between objects the user owns
- [ ] API object and function authorization on every sensitive endpoint
- [ ] Direct access to admin or internal functions with a normal test account

## Authentication and session

- [ ] Login rate limiting and account lockout behavior
- [ ] Password reset token expiry, reuse, and account binding
- [ ] Session invalidation after logout and password change
- [ ] Multi-factor enrollment, recovery, and bypass paths with test accounts
- [ ] OAuth redirect, state, and account linking behavior where in scope

## Input handling

- [ ] Injection surfaces in search, filters, sorting, and identifiers
- [ ] Reflected, stored, and DOM cross-site scripting surfaces
- [ ] Server-side request forgery surfaces in URL fetch, import, and webhook features
- [ ] Template, expression, and deserialization surfaces where the stack suggests them
- [ ] Path traversal in file download and preview features

## File handling

- [ ] Upload type, size, name, and content validation
- [ ] Stored file access control and predictable file locations
- [ ] Archive extraction and document conversion features
- [ ] Download authorization for files owned by another test account

## Business logic

- [ ] Price, quantity, discount, credit, and balance manipulation with test data
- [ ] Race conditions on one-time actions such as coupon or credit redemption
- [ ] Workflow steps skipped, repeated, or completed out of order
- [ ] Rate limits on sensitive actions such as invites, resets, and exports
- [ ] Mass assignment of role, owner, status, or balance fields

## API specific

- [ ] Excessive data exposure in list and detail responses
- [ ] Missing pagination or resource limits that the program accepts as valid
- [ ] Deprecated API versions still reachable in scope
- [ ] GraphQL introspection, batching, and field authorization where in scope
- [ ] Webhook signature verification and replay handling

## Configuration and data exposure

- [ ] Sensitive data in responses, logs shown to users, and error messages
- [ ] Public storage, backups, or debug endpoints that are explicitly in scope
- [ ] Security headers and cookie flags as supporting evidence, not as a standalone claim unless the program accepts them
- [ ] Known vulnerable components only when exploitability in scope is proven

## Duplicate and hypothesis gate

- [ ] Program expected value, time box, and kill criteria recorded
- [ ] Duplicate search covered root cause, invariant, endpoint, parameter, field, config key, consumer, and sibling terms
- [ ] Match classified as exact, same family, adjacent, new variant, or unknown
- [ ] One-sentence differentiator written before active traffic
- [ ] Hypothesis card names actor, victim, invariant, consumer, minimum proof, and kill condition
- [ ] Approval budget counts challenge, authentication, retries, polling, stream connects, and cleanup

## Code, client, and config audit

- [ ] Entry points, trust boundaries, privileged roles, and crown-jewel assets mapped
- [ ] Authorization and proof binding checked for actor, account, key, challenge, audience, expiry, nonce, and single use
- [ ] State transitions checked for partial update, multi-op atomicity, replay, restart, genesis, import, and migration
- [ ] Parsers checked for missing, null, empty, unknown, duplicate, case-variant, Unicode, wrong-type, and boundary values
- [ ] Config validators traced to consumers and fail-open or fail-closed behavior
- [ ] Retry and idempotency checked under timeout, reset, partial body, malformed success, and status-blind 2xx
- [ ] Client trust checked for balance, frontier, pending, certificate, price, finality, identity, and error classification
- [ ] Recovery checked with dummy vectors for passphrase normalization, account index, derivation path, coin type, and address/public-key validation
- [ ] Cloned-code manifest, lockfile, lifecycle scripts, and integration tests inspected before execution

## Impact ladder

- [ ] Observation separated from contract break
- [ ] Reachable actor and prerequisites identified
- [ ] Consumer that acts on the bad value or state identified
- [ ] Exact asset, right, data, balance, or decision changed
- [ ] Victim impact distinguished from self-impact and intended behavior
- [ ] Fail-open path grants a real right or skips a real protection
- [ ] Typo, schema, default, header, version, or UI issue has a harmful consumer before promotion

## Before reporting

- [ ] Asset confirmed in scope
- [ ] Reproduced from a fresh session or clean local fixture
- [ ] Proof uses only test accounts, dummy keys, and test data
- [ ] Duplicate check completed and differentiator recorded
- [ ] Evidence redacted
- [ ] CWE, program severity, impact, and remediation drafted
- [ ] Negative results and requests used recorded in the tracker
