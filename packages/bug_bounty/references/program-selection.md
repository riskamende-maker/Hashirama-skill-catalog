# Program Selection and Expected Value

Use this before committing serious time to a program. A large headline reward is not expected value. Score what the user can actually reach, prove, get accepted as non-duplicate, and collect.

## Collect comparable facts

Record the observation date and source for every number. Separate verified facts, reporter claims, and inference.

### Reward reality

- Currency and liquidity: cash, stablecoin, listed token, unlisted token, points, or provisional credit.
- When payment happens, who decides severity, whether amounts are discretionary, and whether a pool cap or launch condition can delay or erase value.
- Minimum and typical paid severity, not only the critical headline.
- Payout method, KYC, country or age limits, tax or identity requirements, wallet binding, and whether the user can complete them.
- Deadline, testing window, disclosure rules, and whether the program is new, relaunched, or already mature.

Discount illiquid, provisional, launch-dependent, or discretionary rewards heavily. Do not convert them to cash value without a verifiable market and payment date.

### Competition and triage reality

- Total reports, public reports, open backlog, new reports per week, and researcher count when published.
- Duplicate, invalid, withdrawn, accepted, fixed, and paid counts or rates. State the denominator; public-report rates are not whole-program rates when most reports are private.
- Fixed and paid severity distribution. A program whose fixes are overwhelmingly minor has a different realistic ceiling from its reward table.
- Backlog age and response pattern when visible. A large open queue can delay validation and increase duplicate risk.
- Leaderboard concentration only as a saturation signal, not as proof that no bugs remain.
- Whether titles and statuses are reporter claims, triager decisions, accepted findings, fixes, or paid awards.

### Reachability

- Scope breadth and depth: assets, roles, features, source code, APIs, mobile builds, test environment, and recently changed surfaces.
- Source availability and whether the deployed version can be tied to a commit.
- Test accounts, second accounts, roles, tenants, test data, credits, tokens, providers, or other prerequisites the user can obtain legitimately.
- Documentation, disclosed reports, known-issue lists, changelogs, and duplicate search quality.
- Required tools, hardware, paid services, chain funds, or specialist knowledge.
- Safety and approval cost: traffic, state changes, transactions, load, account creation, or cloned-code execution needed for minimum proof.

## Expected-value score

Score each factor 0-5, then explain the score in one line. Do not hide uncertainty behind arithmetic.

| Factor | 0 | 5 |
| --- | --- | --- |
| Collectable reward | illiquid or unreachable | realistic paid severity with clear payout |
| Uniqueness headroom | saturated siblings everywhere | new or lightly covered surface |
| Proof access | missing accounts/data/source | own test data and local or read-only proof |
| Impact fit | only weak classes likely | reachable money, data, auth, or integrity impact |
| Triage quality | huge backlog, opaque duplicates | searchable history and timely decisions |
| Cost efficiency | days of setup for one lead | useful hypothesis within a short time box |

Use a simple planning estimate when numbers exist:

`EV signal = realistic reward × uniqueness chance × proof chance × acceptance chance × collection chance ÷ hours`

Treat the result as a ranking aid, not a promise. Use ranges when duplicate or payout data is private. Penalize missing prerequisites to zero when they block proof.

## Choose a lane

Prefer one lane with a concrete advantage:

- New feature or recent change with incomplete coverage.
- Source-available component where static audit can find root causes before traffic.
- Business workflow the user understands better than generic scanners.
- Client, SDK, CLI, wallet, or config consumer that can be proven locally.
- Authorization boundary with two legitimate test accounts.
- Documentation or contract drift that changes a security or financial decision.

Avoid lanes chosen only because they look quiet. Private reports may already cover them, and quiet can also mean low impact or inaccessible proof.

## Kill criteria

Agree kill criteria before hunting. Examples:

- No distinct hypothesis after the agreed recon time box.
- Every promising root cause maps to a public duplicate family or known issue.
- Minimum proof needs unavailable accounts, funds, data, source, or unsafe traffic.
- Realistic reward is illiquid, too delayed, or below the user's time threshold.
- Backlog or duplicate rate makes acceptance unlikely even for a correct finding.
- The only remaining leads are typo, schema, default, header, version, or UI observations without a harmful consumer.
- Scope, safe harbor, payout, or KYC requirements are unclear or impossible for the user.
- Continued work would repeat a saturated path recorded in the tracker.

When a kill criterion fires, stop or switch programs deliberately. Record the evidence, saturated families, weak observations, and reopening trigger, such as a new feature, source release, scope expansion, or payout change.

## XE lesson encoded here

A testnet program can advertise large token tiers while most visible fixes are minor, duplicate closures dominate public outcomes, rewards wait for mainnet, and key proof paths need unavailable credits or cloned-code execution. That combination demands duplicate-first work, small approval budgets, and early program switching rather than more scanning.
