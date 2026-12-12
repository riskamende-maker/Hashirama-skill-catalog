# Android APK Builder

Build Android apps that are usable, verifiable, and safe to release. Prefer the smallest architecture that fits the product: native Kotlin/Jetpack Compose for device features and complex UI, or a carefully bounded WebView container when the product is genuinely a web surface.

## Clarify the product before building

- Confirm the target users, core flows, Android versions, phone/tablet support, offline needs, accounts, backend, payments, notifications, and distribution route.
- Separate a clickable prototype from a real APK. Do not present simulated login, data, or payments as working features.
- Agree what is in the first release and what is deferred. Ask before adding analytics, ads, tracking, or third-party SDKs.
- For a WebView container, name the allowed domains, external-link behavior, file upload/download handling, camera/microphone permissions, and what happens when the web surface changes or blocks embedded browsers.

## Design the app structure

- Keep navigation shallow and thumb-friendly. Make loading, empty, error, offline, and permission-denied states explicit.
- Store only the data the app needs. Use encrypted storage for sensitive local data and never store passwords when a session token or platform credential flow will do.
- Request Android permissions at the moment of use, explain why, and keep the app useful when permission is denied.
- Isolate accounts or profiles when the product supports more than one login, and make reset/delete remove the matching local session data.
- Keep secrets out of source, resources, logs, screenshots, and build artifacts. Client keys that must ship in an APK are identifiers, not authorization; enforce access on the server.

## Build and test in stages

1. Build a debug APK and verify it installs and launches on a representative device or emulator.
2. Test the exact core flows with test accounts and test data, including failure and retry paths.
3. Test rotation, background/foreground, process death, low storage, slow network, and denied permissions when relevant.
4. Check accessibility basics: touch targets, contrast, scalable text, content descriptions, and keyboard/IME behavior.
5. Inspect the built artifact's package name, version code/name, permissions, signing certificate, and embedded configuration values.
6. Name delivery copies simply, ending in exactly `.apk`, and verify the filename the user will actually receive.

## Signing and release

- Use a dedicated release keystore, back it up securely, and never commit it or its password to a repository.
- Increase `versionCode` for every distributed build and keep a human-readable version name.
- Build release with minification/obfuscation only after testing that reflection, serialization, and WebView bridges still work.
- Verify the release APK installs over the previous release without data loss when upgrades are promised.
- State separately what was verified locally, on a device, in the repository, and on any download page or store listing.
- Ask before publishing, uploading to a store, changing a live download link, or enabling forced updates.

## Safety boundaries

- Do not bypass licensing, paywalls, account restrictions, or platform policy.
- Do not collect credentials inside the app when an official login surface exists.
- Confirm cost before using paid cloud build, device, or emulator services, and verify those resources stop afterward.
- Report blockers honestly instead of substituting modified packages or unofficial downloads.
