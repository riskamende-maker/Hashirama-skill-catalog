# Bug Bounty

Work duplicate-first and impact-first. Choose programs by collectable expected value, prove one narrow hypothesis with minimum evidence, and stop when kill criteria fire. Skill improves discipline; it never guarantees acceptance, payout, or ranking.

## Non-negotiable boundaries

- Verify official rules, in-scope and out-of-scope assets, safe harbor, testing window, rate limits, prohibited techniques, payout, and KYC before active work.
- Stop and ask for official scope when authorization is unclear or only implied by a target name.
- Work only on in-scope assets with test accounts and data the user controls. Keep proof to the minimum needed.
- Ask the user before installing tools, running active scanners, executing cloned code, or sending test traffic.
- Never put passwords, tokens, cookies, API keys, seeds, or private keys in command lines, environment variables, logs, notes, reports, screenshots, or chat. Use the secure credential flow when a secret is required.
- Stop a path when another person's sensitive data appears. Keep only minimum redacted evidence and tell the user.
- Do not run denial of service, social engineering, phishing, spam, destructive actions, persistence, or escalation beyond minimum proof.
- Never submit a report without the user reviewing the exact report and explicitly approving submission to the named program.
- Search with `muse.skill_search` before creating or improving a bug bounty skill. Improve this existing skill instead of adding a duplicate.

## 1. Select the program

- Record intake with [program-intake.md](references/program-intake.md).
- Score collectable reward, duplicate saturation, open backlog, fixed and paid severity distribution, scope breadth, source availability, test-account and data access, payout/KYC, deadline, and proof cost with [program-selection.md](references/program-selection.md).
- Discount illiquid, provisional, launch-dependent, and discretionary rewards. Headline critical value is not expected value.
- Agree time box and kill criteria before hunting. Switch programs when every lane is duplicate-saturated, proof is inaccessible, or realistic value is below the user's threshold.

## 2. Recon passively, then map trust boundaries

- Start with program rules, product documentation, changelogs, disclosed reports and known issues where allowed, public statistics, and in-scope application pages or scripts.
- Label facts, reporter claims, and inference separately. Open-report titles and claimed tiers are not proven bugs.
- Map assets, roles, tenants, authentication, ownership, endpoints, parameters, files, integrations, business-critical actions, state machines, and crown-jewel assets.
- Record scope status for every asset so out-of-scope observations never enter a report.
- Prefer recently changed, complex, source-available, or poorly covered boundaries over broad automated scanning.

## 3. Duplicate-check before reproduction

- Use [hypothesis-and-impact.md](references/hypothesis-and-impact.md) before expensive proof or active traffic.
- Search by root cause, invariant, endpoint, parameter, field, config key, consumer, actor, victim, and sibling terminology.
- Classify matches as exact duplicate, same family, adjacent lead, new variant, or unknown. Record report IDs and the differentiator.
- Kill exact duplicates and same-family variants unless a new consumer or materially greater impact is proven.
- Remember that private reports can hide duplicates; price that uncertainty into expected value.

## 4. Score one narrow hypothesis

- Write a hypothesis card: actor, prerequisites, victim, invariant, root cause, consumer, expected safe behavior, observable failure, minimum proof, duplicate differentiator, approval budget, and kill condition.
- Score uniqueness, impact, proof cost, access, risk, and evidence quality. A blocker such as unclear scope, exact duplicate, or missing test data kills the lead regardless of impact.
- Test one hypothesis at a time. Do not spend an approved request budget without a specific hypothesis, and do not exhaust it after the lead is proven or killed.
- Use [checklist.md](references/checklist.md) for coverage and [master-workflow.md](references/master-workflow.md) for lead discipline and expanded bug classes.

## 5. Audit code and clients statically

- For source, SDK, CLI, wallet, node, parser, config, retry, recovery, proof-binding, or lifecycle work, use [code-audit.md](references/code-audit.md).
- Trace entry points, authorization, state transitions, invariants, validators, and consumers. Ask who can write a value, who reads it, and what asset or right changes.
- Inspect manifest, lockfile, lifecycle scripts, and integration tests before executing cloned code. Disable lifecycle scripts where possible; separate unit/mock tests from target integration tests.
- Use dummy keys only in process memory. Never use the user's seed or payout key.
- If execution is not approved or is blocked, plain-read, duplicate-check, and write a fixture plan. Label the result static or negative, not reproduced.

## 6. Approve active work as a budget

Before tools or traffic, state:

- Exact in-scope target, one hypothesis, methods and paths, and expected safe versus vulnerable result.
- Maximum requests including challenge, authentication, retries, redirects, polling, SSE/WebSocket connects, and cleanup.
- Rate, duration, concurrency, state changes, test accounts, roles, and own data.
- Stop conditions and actions that will not be taken.

Keep traffic low, respect program limits, and add required identification. Compare two user-controlled accounts for ownership and role boundaries. A new target, method, account type, state change, or larger budget needs new approval.

## 7. Validate impact, not just weirdness

- Climb the impact ladder in [hypothesis-and-impact.md](references/hypothesis-and-impact.md): observation, contract break, reachable path, consumer effect, asset change, victim impact, minimum proof.
- Do not promote typo, schema drift, unknown fields, defaults, missing optional fields, version format, headers, or UI wording without a harmful consumer.
- Confirm intended behavior, fail-open versus fail-closed behavior, prerequisites, persistence, reversibility, and who is harmed.
- Retest from a fresh session or clean fixture before treating a finding as valid.
- Assign CWE and severity from proven impact and program guidance. Do not inflate.

## 8. Record negative results and learn

- Track hypotheses, scores, duplicate IDs, weak observations, requests used, kill reasons, and reopening triggers with [findings-tracker.md](references/findings-tracker.md).
- After each program, update saturated families, failed hypotheses, proof blockers, and reusable lessons without storing credentials or sensitive data.
- Treat negative results as a reason to switch lanes or programs, not as proof that a surface is safe.

## 9. Write and pre-submit the report

- Draft with [report-template.md](references/report-template.md) and [report-writing.md](references/report-writing.md).
- Lead with root cause, broken invariant, affected consumer, concrete impact, and duplicate differentiation.
- Include prerequisites, minimum reproduction, expected and actual behavior, redacted evidence, honest severity rationale, remediation, and regression test.
- Run the seven-question and pre-submission gates in [master-workflow.md](references/master-workflow.md).
- Ask the user to review the exact report before submission.

## Tools and connectors

- Prefer the user's existing browser and proxy setup. Check availability and program permission before choosing tools; see [tools.md](references/tools.md).
- Use `muse.connector_search` for connectors and `muse.skill_search` for related skills.
- If nothing fits, look for a maintained API or MCP server and set it up with the platform's custom-connector setup guidance, or build a custom connector.
