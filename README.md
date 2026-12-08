# Quiz IQ — Android APK project

This repository packages the current Quiz IQ Khmer Quiz Video Maker HTML app inside a native Android WebView shell.

## Build APK with GitHub Actions (Android phone only)
1. Create a new GitHub repository named `Quiz-IQ-Android`.
2. Upload the complete contents of this folder to the repository root (not the outer folder itself).
3. Open the repository's **Actions** tab and select **Build Quiz IQ APK**.
4. Tap **Run workflow**. A push to `main` or `master` also starts a build automatically.
5. When the run finishes, open it and download the `Quiz-IQ-debug-apk` artifact. Extract it and install `app-debug.apk` on Android.

## App details
- App label: Quiz IQ
- Package ID: `com.quiziq.app`
- Version: 1.0.0 (debug build)
- Minimum Android: Android 10 (API 29)
- HTML source: `app/src/main/assets/index.html`
- Launcher icon: `icon-512.png` and Android mipmap assets

## Important
- This workflow builds a **debug APK**, not a Play Store release APK. A signed release requires a private keystore and GitHub Secrets.
- Gemini/OpenAI/ElevenLabs features need the user's own API key and internet access.
- The app's local Admin PIN/key generator is a client-side convenience only; it is not secure server authentication.
- Video export uses Android's Downloads media store bridge. Test on your target phone after installation; Android WebView codec support can vary by device.
