# Hypothesis, Duplicate, and Impact Discipline

Use this before expensive reproduction or active traffic. The goal is one narrow, distinct, provable hypothesis—not a pile of observations.

## Duplicate-first workflow

Check duplicates before building a proof, then again before drafting.

Search by more than the bug-class name:

- Root cause and broken invariant.
- Endpoint, function, parameter, field, config key, file, and consumer.
- Error text, state transition, actor, victim, and asset changed.
- Synonyms and sibling variants: retry, replay, stale, cache, pagination, truncation, case normalization, unknown field, default, fail-open, and status-blind handling.
- Program known issues, disclosed reports, public titles, changelogs, fixed issues, and the user's tracker.

Classify each match:

| Class | Meaning | Action |
| --- | --- | --- |
| Exact duplicate | Same root cause and impact, even with different wording | Kill; record the ID |
| Same family | Sibling endpoint, field, or transition with the same invariant failure | Kill unless a new consumer or materially greater impact is proven |
| Adjacent lead | Related surface but different root cause or trust boundary | Keep only with an explicit differentiator |
| New variant | Different root cause, actor, consumer, or asset/harm | Score and test narrowly |
| Unknown | Private reports or weak search prevent a conclusion | Price duplicate risk into expected value |

Titles in new or triaging states are reporter claims. Duplicate closures still prove that a root-cause family was already submitted. Absence from public search never proves uniqueness.

Write the differentiator in one sentence before testing:

> Unlike [known ID/family], this path breaks [invariant] in [consumer], allowing [actor] to change [asset/right/data] for [victim].

If that sentence cannot be written without speculation, do not spend active traffic yet.

## Hypothesis card

Create one card per lead:

- Asset and scope basis:
- Actor, prerequisites, and victim:
- Invariant that should hold:
- Suspected root cause:
- Consumer that acts on the bad value or state:
- Expected safe behavior:
- Observable failure:
- Minimum proof:
- Duplicate matches and differentiator:
- Approval budget needed:
- Kill condition:

A hypothesis is narrow when one result can confirm it, one result can kill it, and the proof does not require exploring unrelated surfaces.

## Hypothesis scoring

Score 0-5 and record the reason:

| Factor | Question |
| --- | --- |
| Uniqueness | How much duplicate headroom remains after root-cause search? |
| Impact | What money, data, rights, integrity, availability, or safety changes? |
| Proof cost | Can minimum proof be local, read-only, or few-request? |
| Access | Are accounts, roles, data, source, and prerequisites available? |
| Risk | How much traffic, state change, or user impact could testing cause? |
| Evidence quality | Will the result be deterministic and triager-readable? |

Prioritize high uniqueness, impact, access, and evidence with low proof cost and risk. Do not average away a blocker: missing proof access, unclear scope, or an exact duplicate kills the lead regardless of impact.

Use expected value qualitatively:

`priority = uniqueness × impact × proof chance × acceptance chance ÷ cost and risk`

Re-score after every duplicate match, static-audit result, or failed proof. Stop when the score falls below the program kill threshold.

## Impact validation ladder

Promote a lead only one rung at a time:

1. **Observation** — a value, default, schema, UI, error, or timing differs from expectation.
2. **Contract break** — documentation, schema, invariant, or intended behavior says it should not happen.
3. **Reachable path** — a real actor can trigger it under stated prerequisites.
4. **Consumer effect** — code or a user decision acts on the bad value/state.
5. **Asset change** — money, data, rights, identity, integrity, availability, or safety changes.
6. **Victim impact** — someone other than the tester, or a protected system property, is harmed.
7. **Minimum proof** — own-account or local evidence shows the change without excess access.

Do not promote typo, schema drift, unknown fields, defaults, missing optional fields, version format, headers, or UI wording past rung 2 without a harmful consumer. Ask:

- Who is affected, and did they need unusual action?
- What exact asset, right, balance, record, or decision changes?
- Is the behavior intended, documented, fail-closed, or only self-impacting?
- Does a later validator, consumer, or state transition neutralize it?
- Is the effect persistent, reversible, bounded, or merely cosmetic?
- What is the smallest evidence that proves the harmful rung?

Fail-open behavior matters only when the open path grants a real right or skips a real protection. Fail-closed weirdness is usually weak unless it creates a proven availability or lockout impact accepted by the program.

## Approval budget

Before active work, present and record:

- Exact in-scope target and asset.
- One hypothesis and expected safe versus vulnerable result.
- Methods and paths or actions.
- Maximum request count, including challenge, authentication, retries, redirects, polling, SSE/WebSocket connects, and cleanup.
- Rate, duration, concurrency, and total data or state changes.
- Test accounts, roles, and own data to be used.
- Stop conditions and what evidence will be redacted or discarded.
- What will not be done.

Count every request the test causes. Do not spend the full budget merely because it was approved. Stop when the hypothesis is killed, proven with minimum evidence, or another person's data appears. A new method, target, account type, state change, or larger budget needs new approval.

## Negative results

Record dead ends as assets:

- Hypothesis and score before testing.
- Duplicate IDs and family boundaries.
- Static evidence and why it was intended, fail-closed, unreachable, or weak.
- Requests actually used, including zero when duplicate checks killed the lead.
- Weak observations and the missing consumer or impact.
- Kill reason and reopening trigger.

Negative results prevent repeating saturated work and make program switching rational. Never present them as proof that the whole surface is safe.
