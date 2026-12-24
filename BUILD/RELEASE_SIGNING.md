# Release signing configuration

The release workflow verifies that each generated APK is signed with `apksigner`, but it cannot infer whether a certificate is the authorized production signer. The existing app Gradle project must define its release `signingConfig`; none was present in the supplied repository.

If a private keystore is required:

1. Add the keystore bytes as a GitHub Actions secret such as `ANDROID_KEYSTORE_BASE64`.
2. Store the keystore password, key alias, and key password as separate secrets (`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`).
3. Configure the app's existing Gradle release signing configuration to read those secrets from the environment, decode the keystore to a temporary runner path, and use that path for the release build.
4. Ensure the temporary file is not copied into build artifacts or logs. Never commit keystore files or secret values.
5. Verify the resulting APK signing certificate against the expected production certificate before distributing it.

These are recommended secret names only; the current workflow does not consume them because no signing configuration or source project exists to integrate safely. Do not use the APK's embedded debug-style certificate as a production signing key.
