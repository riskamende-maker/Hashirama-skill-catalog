# Source and Adaptation Note

- Source repository: https://github.com/shuvonsec/claude-bug-bounty
- Source folders reviewed: `skills/bug-bounty` and `skills/report-writing`
- Source commit reviewed: `82f4512ec432765297c36e6b3ef7dc3fe5a58be2`
- License: MIT License
- Copyright: Copyright (c) 2026 Claude Bug Bounty Hunter Contributors

The upstream folders each contained only a `SKILL.md`. Their material was adapted and condensed into `master-workflow.md` and `report-writing.md` inside this single `bug_bounty` skill package, instead of creating duplicate skills.

Adaptation changes:

- Converted the material to the Muse custom skill structure with `skill.yaml`, a main `SKILL.md`, and references.
- Kept the existing authorization, scope, test-account, redaction, and user-approval rules as overriding constraints.
- Removed references to upstream tools and other upstream skills that are not part of this package.
- Removed instructions to place cookies or bearer tokens in command lines or environment variables.
- Removed or bounded instructions involving secret exfiltration, persistence, lateral movement, and escalation beyond minimum proof.
- Kept impact-first validation, lead discipline, expanded coverage areas, the seven-question gate, pre-submission gates, and platform report guidance.
- Additional original guidance covers program selection, duplicate-first hypothesis and impact discipline, static code-audit and cloned-code safety, approval budgets, negative-result tracking, and learning-loop practice.

## Package license

The custom and adapted material in this package is licensed under the MIT License in `../LICENSE`, to the extent the relevant rights are held by Hashirama | $enju. Upstream material remains subject to the upstream copyright and MIT License identified above; that attribution must be retained and is not replaced by the package license.
