# KAS SP BEKASI

Android WebView wrapper for the deployed Google Apps Script web application.

## App details
- App name: KAS SP BEKASI
- Package: `com.kasspbekasi.app`
- Web app: configured in `MainActivity.java`

## Build APK with GitHub Actions
1. Upload the contents of this folder to the root of the GitHub repository `KAS-SP-BEKASI`.
2. Commit the files to the `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build KAS SP BEKASI APK** and wait for the workflow to finish.
5. Open the completed run and download the artifact named `KAS-SP-BEKASI-debug-apk`.
6. Extract the ZIP; it contains `app-debug.apk`.

The first build is a **debug APK** for testing. For public distribution, create a signed release APK and keep its signing key private.

## Notes
- The app loads the published Apps Script `/exec` URL directly.
- The Android device needs internet access.
- If the Apps Script deployment URL changes, update `APP_URL` in `MainActivity.java`.
