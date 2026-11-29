# Arco Browser — starter Android project

This is a starter Android Studio project for **Arco Browser**.

## Included
- Android WebView browser engine
- Address/search bar (Google search)
- Back, Forward, Reload and Home controls
- Small starter host-based ad/tracker blocklist
- Minimum Android version: API 27 (Android 8.1)

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder in Android Studio.
3. Allow Gradle sync and install the Android SDK platform 34 if prompted.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the generated APK location.

## Important limitations
- This is a starter project, not a finished production browser.
- The sample ad blocklist is intentionally small and will not block every ad.
- Android WebView does **not** support Chrome Web Store extensions. Extension support requires a different browser engine/architecture.
- This project has not been compiled or tested on a physical device in this environment.
- For a public release, add a maintained filter list, privacy controls, downloads, tabs, safe browsing, error handling, and security review.
