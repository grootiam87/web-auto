# Browser Lab — Android source project

A standalone native Android starter for authorized browser UI testing. It is a safe, deliberately reduced redesign, not a port of the original account checker. No external PC, server, root, Python, or ADB is needed when the app runs.

## Included
- Local WebView fixture with four automated checks: page title, sample input, button click, and output assertion.
- Start, pause/resume, stop, timestamped logs, and text report export using Android's document picker.
- Manual HTTP(S) URL launch through Android's browser chooser (installed handlers vary by device).
- No INTERNET or Accessibility permissions; no login, credential handling, account enumeration, security-evasion features, or automation of external installed browsers. The automated checks only run on the bundled offline page.
- Java 17 source, Android Gradle Plugin 8.7.3, compile/target SDK 35, min SDK 26. No CPU-specific native libraries.

## Build on Android Studio
1. Extract this archive and open its project root in Android Studio.
2. Use JDK 17, install Android SDK platform 35 and Build Tools 35.0.0 through SDK Manager, and use Gradle 8.9 (installed locally; no wrapper binary is bundled).
3. From a terminal in the project root with those tools configured, run `gradle assembleDebug`. Alternatively configure the local Gradle installation in Android Studio, sync, and use Build > Build APK(s).
4. Output: `app/build/outputs/apk/debug/app-debug.apk`.
5. Transfer the APK to your phone, open it and allow installs from the chosen trusted file manager when prompted. Revoke that permission afterward if desired.

## Optional cloud build from a phone
A GitHub Actions workflow is included at `.github/workflows/build.yml`. Upload the extracted project (including the hidden `.github` folder) into a repository you control. In GitHub, open Actions, choose Build debug APK, and run it manually. After a successful run download the artifact, extract the APK and install it. The workflow uses hosted Android tooling and Gradle; GitHub account access and Actions availability are required. No repository or build was created on your behalf.

## Quick test
Open app, wait for Ready, tap Start, and expect four PASS messages and a final PASS. Repeat and try Pause/Resume and Stop. Tap Export report and select a location. Try the browser chooser with the example URL. External browser actions are manual.

## Verification and limitations
Source archive only. The environment that generated the project had Java but no Android SDK or Gradle and could not download them; no APK compilation, signing, emulator, or device testing was performed. XML and archive structure were checked. The debug APK produced by a successful build is for development/testing, not a release-signed distribution. Logs are session-local (restored on ordinary Activity recreation); use Export to keep them. Leaving the app pauses a running local test.
