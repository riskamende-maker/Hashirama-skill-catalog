# Android Release Checklist

- [ ] Core flows pass with test accounts and test data
- [ ] Fresh install and upgrade install both verified
- [ ] Package name, versionCode, versionName, and signer verified in the built APK
- [ ] Permissions reviewed; every permission has a user-visible reason
- [ ] No secret, keystore, password, token, or private data in source or artifact
- [ ] Offline, error, empty, and permission-denied states checked
- [ ] Upload, download, camera, microphone, share, and deep links checked when used
- [ ] Release filename ends in exactly `.apk`
- [ ] Download page/store label matches the artifact version
- [ ] Rollback or previous-version plan named before publishing
