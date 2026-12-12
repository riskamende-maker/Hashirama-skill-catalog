# Bug Bounty Report Template

## Title

[Bug class] in [exact asset or feature] allows [actor] to [impact] [victim scope]

## Summary

One short paragraph: root cause, broken invariant, affected consumer, and concrete impact.

## Affected asset

- Program:
- Asset, endpoint, function, or config key:
- Version or commit, when relevant:
- Scope confirmation:
- Test account role:

## Root cause and invariant

- Invariant that should hold:
- Code, validation, authorization, or state-transition failure:
- Consumer that acts on the bad value or state:
- Why later checks do not neutralize it:

## Prerequisites

- Actor account or role needed:
- Feature, setting, state, or data needed:
- Victim action required, if any:
- Other conditions:

## Steps to reproduce

1. First step with test account or dummy data.
2. Second step.
3. Observe the exact asset, right, data, or decision change.

## Expected behavior

What should have happened under the documented contract or invariant.

## Actual behavior

What happened instead, with the minimum proof needed.

## Impact

- Who is affected:
- What the attacker gains or changes:
- Persistence, reversibility, and bounds:
- Limits and prerequisites that reduce impact:

## Evidence

Redacted requests, responses, screenshots, local fixture output, or video. Remove tokens, cookies, passwords, seeds, private keys, full signatures when unnecessary, and personal data.

## Severity

- CWE:
- Program severity:
- CVSS score and vector, when the program uses CVSS:
- Justification tied to proven impact:

## Duplicate differentiation

- Prior findings and known or disclosed issues checked:
- Closest report IDs or families:
- Exact root-cause, consumer, actor, or impact difference:
- Why this is not merely a sibling variant:

## Remediation

Concrete root-cause fix, defense-in-depth where useful, and a regression test that would have caught the issue.
