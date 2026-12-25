# XAUUSD Profit Calculator

Android APK project. The app starts with a daily target of $85, profit per winning trade $5, and loss per losing trade $5.

## Build APK through GitHub
1. Create a new empty GitHub repository.
2. Upload the contents of this folder to the repository root (not the containing folder).
3. Open the **Actions** tab and allow GitHub Actions if prompted.
4. Wait for **Build Android APK** to finish.
5. Open the completed workflow run, find **Artifacts**, and download `XAUUSD-Profit-Calculator-APK`.
6. Extract the ZIP and install `app-debug.apk` on your Android phone. Allow installation from this source if Android asks.

Every push to `main` also triggers a new APK build. Trade entries are stored locally on the phone using app preferences.

This is a debug APK for testing, not a Play Store release build.
