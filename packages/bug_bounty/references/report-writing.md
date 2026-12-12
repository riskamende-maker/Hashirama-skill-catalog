# Report Writing

Adapted for Muse from the upstream report-writing skill listed in [SOURCE.md](SOURCE.md). Use it after validation and before submission.

## Core rule

- State only impact that was proven with test accounts, dummy data, or a clean local fixture.
- Lead with root cause, broken invariant, affected consumer, and the exact asset or right changed.
- Avoid theoretical wording when the proof shows a concrete result.
- Name the endpoint or feature, required role, affected users, and data or action involved.
- Keep the tone direct and human, with no filler and no severity inflation.
- Do not dress up typo, schema, default, header, version, or UI observations as security impact without a harmful consumer.

## Title formula

Use this pattern.

`[Bug class] in [exact endpoint or feature] allows [attacker role] to [impact] [victim scope]`

## Finding folder

Save a complete draft for each validated finding in a user-visible workspace folder chosen for the program.

- Report draft for the target platform
- Submission notes with checklist, caveats, duplicate check, and next action
- Redacted evidence such as screenshots, requests, and responses
- No passwords, tokens, cookies, seed phrases, or personal data in any file

## Platform notes

- HackerOne. Lead with summary, vulnerability details, reproduction steps, impact, recommended fix, and supporting materials.
- Bugcrowd. Lead with description, reproduction steps, proof of concept, expected and actual behavior, severity justification, and remediation.
- Intigriti. Lead with description, reproduction steps, impact, remediation, and attachments.
- Immunefi. Lead with summary, vulnerability details, root cause, proof of concept, impact, and recommended fix. Follow the program rules for on-chain proof and never risk user funds.

## Duplicate differentiation

- Search root cause, invariant, endpoint, parameter, field, config key, consumer, and sibling terminology before drafting.
- Name the closest known report IDs or families when the platform allows it.
- State the exact difference in root cause, consumer, actor, victim, or impact.
- If the only difference is another endpoint or field with the same invariant failure, treat it as same-family and do not submit without materially greater proven impact.
- Private duplicates may still exist; do not claim guaranteed uniqueness.

## Severity

- Score CVSS from the proven attack vector, complexity, privileges, user interaction, scope, and impact.
- Use the program severity guide when it differs from generic CVSS bands.
- Explain downgrade risks honestly, including prerequisites, limited victim scope, and required user action.
- Counter a likely downgrade with evidence, not adjectives.

## Sixty-second pre-submit checklist

- [ ] Asset and technique are in scope
- [ ] Title names bug class, location, attacker role, and impact
- [ ] Root cause, broken invariant, and affected consumer are explicit
- [ ] Steps reproduce from a fresh session or clean local fixture
- [ ] Expected and actual behavior are distinct
- [ ] Impact is concrete and proven, not merely weird behavior
- [ ] Duplicate check and differentiator are recorded
- [ ] Evidence is redacted
- [ ] CWE and severity rationale match the proof
- [ ] Remediation addresses the root cause and includes a regression test
- [ ] User reviewed the exact report and approved submission to the named program
