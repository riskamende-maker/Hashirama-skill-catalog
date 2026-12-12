# Master Workflow

Adapted for Muse from the upstream bug-bounty skill listed in [SOURCE.md](SOURCE.md), then extended with local program-selection, duplicate-first, impact-ladder, and code-audit discipline. The authorization and scope rules in the main skill override any conflicting upstream advice.

## Operating principle

Expected value beats activity. A correct finding in a saturated, illiquid, or inaccessible program can still be a poor use of time. Duplicate checks and consumer tracing come before expensive reproduction.

## Phases

1. **Select.** Score collectable reward, saturation, backlog, fixed severity mix, scope, source, proof access, payout/KYC, and cost with [program-selection.md](program-selection.md). Agree time box and kill criteria.
2. **Learn passively.** Read rules, documentation, changelogs, statistics, disclosed reports, and known issues where allowed. Label facts, reporter claims, and inference.
3. **Map.** Identify crown jewels, trust boundaries, roles, state machines, entry points, consumers, and recently changed features.
4. **Duplicate-check.** Search root cause, invariant, endpoint, parameter, field, config key, consumer, and sibling terms. Classify exact, family, adjacent, new, or unknown.
5. **Score hypotheses.** Use [hypothesis-and-impact.md](hypothesis-and-impact.md). Keep one narrow hypothesis with a differentiator, minimum proof, approval budget, and kill condition.
6. **Audit or test.** Prefer static audit, local fixtures, mocks, and read-only proof before state-changing traffic. Use [code-audit.md](code-audit.md) for source and clients.
7. **Validate impact.** Climb from observation to consumer effect, asset change, victim impact, and minimum proof. Kill intended, fail-closed, self-only, and consumerless weirdness.
8. **Report.** Write root cause, invariant, differentiator, reproduction, impact, redacted evidence, severity, and remediation.
9. **Learn.** Update the tracker, saturated families, failed hypotheses, proof blockers, and program-selection signals. Switch or stop when kill criteria fire.

## Lead discipline

- Keep a hypothesis board with score, duplicate IDs, differentiator, next test, requests used, and kill reason.
- Focus on one lead at a time. Re-score after every duplicate match or failed proof.
- Time-box shallow probing and static reading. More pages read is not progress without a sharper hypothesis.
- Surface stale high-priority leads and reopening triggers when resuming.
- Record zero-request negative results when duplicate checks kill a lead before traffic.

## Authenticated hunting

- Use two test accounts the user controls to compare owner, role, and tenant boundaries.
- Load credentials only through the secure credential flow or the user's own browser session.
- Never place cookies, bearer tokens, passwords, API keys, seeds, or private keys in command lines, environment variables, notes, logs, or reports.
- Stop when a path exposes another person's sensitive data and keep only minimum redacted evidence.

## Expanded coverage

Use these areas only when the asset and technique are explicitly in scope.

- Access control, IDOR and BOLA, mass assignment, privilege escalation, and account takeover paths
- Authentication, password reset, session, OAuth, OIDC, ownership proof, and stream lifecycle
- Injection, cross-site scripting, server-side request forgery, XXE, SSTI, and file upload
- CSRF, race conditions, business logic, cache poisoning, and HTTP request smuggling
- GraphQL field authorization, batching, and excessive data exposure
- SDK, CLI, wallet, retry, idempotency, trust in server responses, recovery, and key derivation
- Parsers, config validators, state transitions, invariants, genesis/import/replay, and consumer fail-open paths
- Subdomain takeover, cloud storage, and infrastructure misconfiguration
- CI/CD workflow injection, untrusted checkout, artifact and cache poisoning, and secrets hygiene
- LLM and agentic AI features, including prompt injection impact, tool permission boundaries, and sensitive data disclosure
- Android or mobile issues only when a mobile app is in scope

## Chaining

- Build a chain only from in-scope findings and test accounts.
- Ask the user before escalating access, chaining findings, or proving impact beyond the minimum needed.
- Do not exfiltrate secrets or personal data, create persistence, move laterally, or modify real user data to prove a chain.
- Report root causes and proven combined impact without inflating unproven steps.

## Seven-question gate

Run this gate before drafting a report.

1. Can the issue be reproduced now with clean proof using test accounts or a local fixture?
2. Does it affect a real user or protected system property without unusual victim action?
3. Is the impact concrete, such as money, private data, rights, integrity, account takeover, or code execution?
4. Is every affected asset and technique in scope?
5. Were root cause, invariant, consumer, and sibling families checked against prior and disclosed issues where allowed?
6. Is the finding absent from the always-rejected list, or does a proven consumer or chain make it valid?
7. Would a triager see a real bug from the title, steps, evidence, differentiator, and impact without speculation?

## Four pre-submission gates

- **Reality:** reachable, reproducible, and not intended behavior.
- **Impact:** actor, victim, asset or right changed, prerequisites, and limits are proven.
- **Deduplication:** exact and same-family matches are recorded; the differentiator is explicit.
- **Report quality:** exact steps, expected and actual behavior, redacted evidence, honest severity, and root-cause remediation.
