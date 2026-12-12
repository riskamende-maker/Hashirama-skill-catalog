# Android Emulator App Preflight

## Check the install path before starting the emulator

- Confirm the exact app, the task it must perform and whether a web version, a desktop version or the user's own phone can do the job sooner. Present that cheaper route before proposing an emulator.

- Verify the app's minimum Android version, CPU architecture, RAM, storage and graphics needs against the planned emulator image and host. Treat an x86_64 image running an ARM-only app as unproven until a small test passes.

- Check whether the emulator image carries a real app store or only store services and stubs. Name what you verified, because an icon or a license-check component is not proof that apps can be installed from a store.

- Identify one legitimate install source before boot, such as the official store or the developer's own download. Check that the source is reachable from the network the emulator will use, since datacenter addresses can face bot checks or anonymous-access denial that a home connection would not.

- Confirm the download is a real installable package before spending emulator time on it. Check the file type, size and publisher signature or hash when available, and treat an HTML page saved with an app filename as a failed download.

- Check whether the app ships as split packages or an app bundle that needs every part installed together. Plan for the complete set from the legitimate source instead of discovering missing parts mid-install.

- Never substitute a modified or cracked package when the legitimate source is blocked. Report the blocker and offer the official route or a different tool instead.

## Agree cost, login and the abort limit up front

- State the hourly cost, what keeps billing while idle, and how the instance is stopped before starting any paid emulator. Get explicit approval for that spend and confirm the stopped state at the end of the session.

- Name the login surface for every account involved, distinguishing the user's browser, the Muse browser, a connector and the emulator itself. Verify the visible signed-in state on that surface before claiming an account is ready.

- Record any free-trial end date and cancellation step before the trial starts. Remind the user before it converts to paid.

- Agree a time and cost budget plus an abort threshold before boot, such as a fixed number of install attempts. Stop at that threshold and report instead of chaining workaround after workaround.

- Prefer scripted or command-line control over slow visual terminal control when the task allows it. Estimate whether the control path is fast enough for the actual work, not only for booting.

## Install and prove the app works

- Install the verified package, launch the app and complete the smallest real action the user asked for. A successful install alone does not prove the app is usable.

- Check performance, input responsiveness and any feature the task depends on, such as audio, stylus, camera or file export. Report limits you observed rather than assuming the full app works.

- Keep credentials out of command lines, logs and screenshots. Stop and ask when a sign-in step needs the user's own action.

## Stop cleanly and report what happened

- Stop paid resources as soon as the task ends or the abort threshold is reached, then verify the stopped state. State what may still be billed, such as stored disks or a running trial.

- Report each blocker in the order it appeared, what you tried, and which checks would have caught it earlier. Separate verified facts from guesses about why a source refused access.

- Offer the next best route with its cost and effort, such as the user's phone, a web version or a different app. Do not restart the same blocked path without a changed condition.


## Alternatives for better results

- Run the app on the user's paired phone when the task is short and the phone can handle it, since that avoids emulator cost and store-image limits entirely.

- Use the service's web or desktop version when it covers the needed feature, and reserve the emulator for features that exist only in the mobile app.

- Test with a small free or already-owned app first when the emulator image itself is unproven, so image problems are separated from target-app problems.
