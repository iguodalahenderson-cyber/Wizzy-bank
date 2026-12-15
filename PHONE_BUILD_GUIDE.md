# Phone-only build guide (demo APK)

This repository includes `codemagic.yaml` for a cloud-built **debug/demo APK**. It is not a Play Store release build and has no real-money functions.

1. Download and extract the ZIP on your Android phone using Files or another archive app.
2. Create a private GitHub repository from your phone at https://github.com/new.
3. Upload the extracted *contents* of `wheezy-money-app-kit` to the repository (not just the ZIP). Include `codemagic.yaml` at the repository root.
4. Create an account at https://codemagic.io/ and connect the GitHub repository.
5. Start the `android-demo-apk` workflow. When it finishes successfully, download `app-debug.apk` from the build artifacts and install it on your phone. Android may ask you to allow installs from that browser/files app.

If uploading folders from a phone browser is difficult, stop and tell me what screen you see; do not share your password or verification codes.

This workflow only builds a demo APK. The mock backend is not automatically deployed or connected to the UI. It does not create a signed Play Store AAB, and it does not enable real transfers, account balances, airtime, or bill payments. Before a public Play Store release, configure signing securely, test the app, add a privacy policy/support details, complete Google Play declarations, and obtain required partner/regulatory approvals for any financial features.
