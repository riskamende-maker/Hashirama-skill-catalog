# Static Code Audit and Cloned-Code Safety

Use this for source-available programs, SDKs, CLIs, wallets, nodes, config systems, and local reproduction planning. Static reading is not runtime proof.

## Start with provenance and boundaries

- Verify the repository is the official one named by program documentation.
- Record commit, version, branch, and how it relates to the deployed target when known.
- Map components, entry points, trust boundaries, privileged roles, crown-jewel assets, and state stores before reading line by line.
- Keep scope explicit: source availability does not make every repository, dependency, or hosted service in scope.
- Search duplicates by root cause and consumer before deep-diving a familiar family.

## Audit map

Trace data and authority across these boundaries:

### Entry points and authorization

- HTTP, RPC, CLI, file, queue, webhook, P2P, plugin, and admin entry points.
- Authentication, ownership proof, role checks, tenant binding, object authorization, and function authorization.
- Identity confusion: account versus public key, user versus service, reporter versus team, operator versus owner.
- Proof binding to actor, account, key, challenge, node, endpoint, audience, expiry, nonce, and single-use state.
- Session, token, challenge, stream, and subscription lifecycle after expiry, logout, revocation, or role change.

### State transitions and invariants

- Legal transitions, terminal states, partial updates, multi-operation atomicity, replay, restart, genesis/import, and migration paths.
- Conservation, balance, quota, threshold, quorum, ordering, uniqueness, and one-time-use invariants.
- Validation before versus after state change; snapshot versus sequential multi-op validation.
- Consumer behavior on missing, invalid, stale, duplicated, or future state.
- Fail-open versus fail-closed defaults and whether the open path grants real rights.

### Parsers and config validators

- Missing, null, empty, unknown, duplicate, case-variant, Unicode-normalized, and wrong-type fields.
- Integer sign, bounds, precision, leading zeros, float conversion, timestamp units, and canonical encoding.
- Whole-value replacement versus patch semantics; zero values that pass relational checks.
- Prefix, namespace, allowlist, threshold, keyset, oracle, minter, representative, and activation config.
- Genesis, replay, import, and recovery paths that skip live validators.
- The consumer for every accepted odd value. No consumer, no promoted impact.

### Client trust, retry, and idempotency

- What the client trusts from a server or node: balance, frontier, pending state, certificate, price, lease, finality, identity, and error classification.
- Ambiguous timeout, connection reset, partial body, malformed success, and status-blind 2xx handling.
- Retry of non-idempotent actions, duplicate signing, false success, stale reads, and reconciliation after uncertainty.
- Binding of responses to the requested account, object, hash, amount, destination, and chain/state version.
- Deadline, abort, confirm, renew, cancel, and recovery surfaces.

### Keys and recovery

- Seed, recovery phrase, passphrase normalization, wordlist encoding, account index, derivation path, coin type, and address/public-key validation.
- Phrase or seed file handling, permissions, substitution, symlink, truncation, and display behavior.
- Cross-client consistency between CLI, SDK, web, and mobile.
- Use only dummy or public test vectors. Never use the user's seed, payout key, or funded wallet.

## Consumer tracing

For every suspicious validator or parser result, trace forward:

1. Where is the value stored?
2. Who reads it?
3. What decision, signature, payment, permission, or state transition uses it?
4. What later check can neutralize it?
5. Who can write it, and what authority did they already have?
6. What asset or right changes for a victim?

Also trace backward to the writer and authorization domain. A governance-only oddity is not a bypass when the writer already holds the relevant threshold and no other domain gains power.

## Cloned-code execution safety

Cloned code is untrusted until inspected. Approval to clone or read is not automatically approval to execute.

Before install, build, import, test, or run:

- Inspect manifest, lockfile, build files, test configuration, and lifecycle scripts such as prepare, preinstall, postinstall, code generation, and native builds.
- Identify integration tests and any script that contacts a target, public node, package registry beyond dependency download, telemetry, or external service.
- Prefer plain file viewing and static search first.
- Ask for specific user approval to execute cloned code when runtime or program risk requires it.
- Disable lifecycle scripts where possible, for example with the package manager's ignore-scripts option, and use locked dependencies.
- Separate unit and mock tests from integration tests. Never run integration tests against a target without separate approval naming target, budget, rate, duration, accounts, and stop conditions.
- Do not install toolchains or dependencies beyond the approved plan.
- Keep dummy keys and secrets in process memory only. Never put user seeds or credentials in files, command lines, environment variables, logs, notes, screenshots, or chat.
- Treat generated files, test fixtures, and evidence as potentially sensitive until redacted.

If execution is blocked or not approved, continue with plain-read static audit, duplicate checks, and a written fixture plan. Label conclusions as static or negative, not reproduced.

## Local proof design

Prefer the smallest deterministic proof:

- Unit test or fixture for a validator, parser, derivation, or state transition.
- Mock server or node for ambiguous responses, retry, false success, and trust-boundary failures.
- Two dummy identities for ownership and authorization boundaries.
- Before/after state showing the exact asset or right changed.
- A safe control case proving the intended path still rejects or behaves correctly.

Record commit, command category, test scope, network isolation, dummy-data use, result, and duplicate differentiator. Do not include secrets or full signatures when a truncated correlation value is enough.
