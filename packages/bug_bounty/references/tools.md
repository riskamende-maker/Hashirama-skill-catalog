# Bug Bounty Tools Guide

Check that a tool is available and allowed by the program before using it. Ask the user before installing tools, running an active scanner, or sending test traffic to a target. No tool is assumed to be preinstalled.

## Core setup

- A browser with a separate test profile for bug bounty accounts.
- A lightweight intercepting proxy chosen by the user, such as mitmproxy, Burp Suite, or Caido. Bind local proxy interfaces to localhost only, keep its CA private, and trust that CA only in a dedicated test browser profile.
- A notes system for scope, assets, hypotheses, findings, and duplicate checks.
- A screenshot or screen-recording tool with redaction before sharing evidence.

## Optional tool categories

Install tools only from official sources, verify checksums or signatures when available, record the version used, and confirm program permission before running them. Installing a tool is not approval to run it against a target.

- Passive subdomain and asset discovery, queried only for root domains the program puts in scope.
- HTTP probing and crawling, always with explicit low thread and rate limits inside the approved request budget; exclude out-of-scope hosts before starting.
- Parameter and content discovery, only where the program allows automated discovery, with small targeted wordlists and every request counted.
- Focused vulnerability scanners, only where the program allows that class of automated testing; constrain workers, rate, duration, templates or payloads, and count every generated request.
- Browser automation for proof in a local lab or an approved target, used to prove rendering or execution rather than as an unrestricted crawler; page loads and API calls count in the approved budget.
- Mobile analysis tools only when the program includes a mobile app in scope.

Provider API keys, if ever needed, go through a secure credential flow, never in command lines, environment variables, logs, or chat.

## Recon categories

- Subdomain and asset discovery tools, used only inside the program scope.
- HTTP probing and crawling tools, kept at a low rate inside program limits.
- JavaScript and endpoint extraction from pages the program puts in scope.
- Public documentation, changelogs, and disclosed reports where the program allows reading them.

## Cloned code and local tests

- Verify the official repository and record the commit before reading or running code.
- Inspect manifest, lockfile, build files, test configuration, and lifecycle scripts before install, build, import, or test.
- Ask for specific approval to execute cloned code. Approval to clone or read is not approval to run.
- Disable lifecycle scripts where possible and use locked dependencies.
- Separate unit and mock tests from integration tests. Integration tests that contact a target need separate approval with target, request budget, rate, duration, accounts, and stop conditions.
- Use dummy keys only in process memory. Never use the user's seed, payout key, or funded wallet.
- See [code-audit.md](code-audit.md) for the full static-audit and execution-safety workflow.

## Safety rules

- Keep automation off until scope, rate limits, and prohibited techniques are confirmed.
- Exclude out-of-scope hosts before any crawl, scan, or fuzzing run.
- Count tool-generated retries, redirects, polling, and stream connects inside the approved request budget.
- Stop a tool when it causes errors, high traffic, or effects on real users.
- Store raw requests and evidence without passwords, tokens, cookies, seeds, private keys, or personal data.
