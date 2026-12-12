# App Backend Fix Verification

## Map the whole path before changing it

- Trace the failing flow from the app screen through client state, API or RPC calls, database tables, storage and auth settings before choosing the fix.

- Search every definition of each changed config value, including source constants, environment examples, build scripts and generated config.

- Identify which definition wins at build time and which value the installed app actually reads at runtime.

- Keep approved product rules unchanged during a technical fix and ask before altering eligibility, retry, quota, pricing or account-binding behavior.

## Verify the backend contract

- Check schema, grants, row-level policies, RPC or function permissions and storage rules together whenever a client flow reads or writes backend data.

- Check auth settings that affect the flow, including email confirmation, redirect allowlists, token refresh, session expiry and password recovery links.

- Test both the allowed path and the denied path with authorized test accounts when the fix touches ownership, roles or private files.

- Confirm the client fetches the authoritative backend record instead of relying only on local cache, a stale signed URL or an empty fallback.

- Store durable private-file paths rather than expiring signed URLs and create a fresh signed URL when the file is displayed.

- Check displayed times against the user timezone instead of assuming server time matches device time.

## Prove the built app contains the fix

- Rebuild after config or source changes and inspect the built artifact for the new value and the absence of the replaced value.

- Test the fixed flow from a fresh session and, when local state could hide the bug, from a fresh install or a second device.

- Exercise the exact user path that failed, including registration, recovery, submission, approval or download steps that depend on backend state.

- Treat silent empty states, blank images and generic errors as unverified until logs or a direct backend read show which step failed.

- Sync any project-required patch, migration file or handoff artifact before reporting the batch done.

- Name the delivery copy of an installable artifact with a simple filename that has no dots before the final extension. Put version details in the message or package metadata and use hyphens or underscores in the filename instead of version dots.

- Verify the filename that will be attached or downloaded before the first send. Confirm it ends with exactly the required extension, such as `.apk`, rather than checking only the local build path.

- Check the received filename first when the user reports that a delivered artifact cannot install. Resend a correctly named copy of the verified artifact before rebuilding or changing the app.

## Report each release surface separately

- State separately what is verified in local source, the live backend, the repository, the built package and the hosted deployment.

- Name the visible version label separately from the package version when a download page or store listing can lag behind the artifact.

- List the checks that passed, the checks that failed and the parts that remain untested or still need a user action.

- Keep live changes inside the approved batch and ask before expanding the fix to a new surface, rule or data migration.


## Alternatives for better results

- Reproduce the failure with the smallest authorized test account or local fixture before applying a live migration.

- Compare a working account, device or environment against the failing one when the same build behaves differently across surfaces.

- Add a regression check for the exact config source, permission or auth setting that caused the failure when the project has a test suite.
