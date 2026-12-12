# Findings and Hypothesis Tracker Template

Track dead ends as carefully as findings. A negative result with duplicate IDs and a kill reason prevents repeated work.

## Program scorecard

| Date | Program | Collectable reward | Duplicate saturation | Backlog | Fixed severity mix | Proof access | Chosen lane | Time box | Kill criteria | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  | hunt, watch, switch, stop |

## Hypothesis board

| Date | Program | Asset | Hypothesis | Invariant | Consumer | Score | Duplicate class and IDs | Differentiator | Status | Requests used | Kill or next step |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  | uniqueness / impact / proof / access / risk | exact, family, adjacent, new, unknown |  | idea, duplicate-check, static, approved, testing, weak, killed, valid, reported | approved / used |  |

## Finding record

| Date | Program | Asset | Root cause | Impact proven | Status | Duplicate check | Severity | Report link |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  | valid, duplicate, invalid, reported, accepted, paid, closed | IDs and differentiator | CWE and program severity |  |

## Notes per hypothesis or finding

- Actor, prerequisites, victim, and asset or right changed:
- Expected safe behavior:
- Observable failure:
- Minimum proof:
- Test accounts and roles used, without credentials:
- Approval budget: target, methods, maximum requests, rate, duration, state changes, stop conditions:
- Requests actually used, including challenge, retries, polling, and stream connects:
- Static evidence, commit, and consumer trace:
- Runtime or local reproduction summary:
- Weak observation and missing impact, when applicable:
- Evidence location and redaction completed:
- User approved submission:
- Program response:
- Retest result:

## Negative-result log

| Date | Lane or family | What was checked | Duplicate IDs | Why it stopped | Reopening trigger |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  | exact duplicate, same family, intended, fail-closed, weak consumer, missing access, unsafe proof, low EV | new feature, source release, scope change, payout change, new differentiator |

## Learning loop

After each program, record without credentials or sensitive data:

- Saturated root-cause families and search terms that found them:
- Hypotheses that failed and why:
- Proof blockers and missing prerequisites:
- Program-selection signals that predicted value or waste:
- Report or triage feedback:
- Skill or checklist change worth keeping:
- Next program lane to prefer or avoid:
