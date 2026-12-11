# Stratagem Command — Fresh Helldivers-inspired Android app

A local-only stratagem input terminal. The app is locked to landscape, has oversized directional controls, lets you create your own stratagem names/sequences, and shows a match alert when you enter a saved sequence.

## Build
The included GitHub Actions workflow builds a debug APK on every push to `main`, or manually from Actions.
Artifact name: `StratagemCommand-APK`.

## Privacy
Stratagem data is stored locally in the app's WebView local storage. No account, server, or network permission is used.

## Upload to GitHub
Upload the contents of this project folder to the root of your repository, keeping `.github/workflows/build-apk.yml`.
