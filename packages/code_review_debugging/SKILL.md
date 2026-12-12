# Code Review & Debugging

Find the mechanism, not just a plausible patch. Reproduce first, change the smallest thing that fixes the root cause, and prove the fix.

## Reproduce and bound the problem

- Restate expected versus actual behavior, affected users, environment, version, and when it started.
- Create the smallest reproduction with test data or a local fixture. Record exact steps, inputs, and outputs without secrets or personal data.
- Read the full error, stack trace, and relevant logs. Separate the first failure from downstream noise.
- Check recent changes, configuration differences, feature flags, dependency versions, and data shape before rewriting code.

## Trace the root cause

- Follow data from entry point through validation, authorization, state changes, storage, and every consumer of the changed value.
- Compare a working path with the failing path: account, role, environment, device, payload, or timing.
- Form one hypothesis at a time and design a check that can prove it wrong.
- Look for boundary failures: null/empty values, timezone and encoding, race conditions, retries, stale cache, partial writes, and permission differences.
- In review, prioritize correctness, security, data loss, and user impact over style preferences.

## Fix minimally and safely

- Keep approved product behavior unchanged unless the user agrees to change it.
- Prefer a narrow fix at the shared boundary over patches in every caller.
- Do not silence errors, broaden permissions, disable validation, or add retries without understanding the failure mode.
- Handle migration and backward compatibility when stored data, APIs, or installed clients are involved.
- Never print or commit credentials while debugging. Redact logs and screenshots before sharing.

## Verify

- Re-run the original reproduction and confirm the exact failing path now passes.
- Run relevant unit, integration, and regression tests. Add a test for the root cause when the project has a test suite.
- Test denied and edge paths, not only the happy path.
- Inspect the built or deployed artifact when configuration is compiled in.
- Report root cause, files changed, checks passed, checks failed, and anything still untested.

## Review output

- Lead with findings ordered by severity, each with file/line context, impact, and a concrete fix.
- Distinguish proven bugs from risks, questions, and style suggestions.
- Say clearly when no blocking issue was found and name the residual test gaps.
