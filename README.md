# SKY CLIENT — Android starter (cloud build)

This is a Java + XML Android starter project. It does not require Android Studio on your computer: GitHub Actions can build the debug APK in the cloud.

## What is included

- Dark blue/purple SKY CLIENT starter screen.
- 52-module catalogue with search and category filters.
- Module switches saved locally with SharedPreferences.
- Three-dot settings dialogs (placeholders for now).
- Button to open the official Minecraft Bedrock app if installed.
- GitHub Actions workflow at `.github/workflows/android.yml` to build an APK.

## Build the APK with GitHub in a browser

1. Sign in to GitHub and create a new repository named `SkyClient`.
2. Choose the option to upload existing files.
3. Extract this ZIP on your device, then upload the **contents** of the `SkyClient_CloudBuild` folder (including the hidden `.github` folder) to the repository's `main` branch.
4. Open the repository's **Actions** tab.
5. Select **Build SKY CLIENT APK**, then choose **Run workflow**. You can also let it run automatically after pushing to `main`.
6. When the run finishes successfully, open it and download the `SKY-CLIENT-debug-apk` artifact.
7. Extract the artifact ZIP to get `app-debug.apk`, then install it on your Android device. Android may ask you to allow installation from the browser or file manager you used.

The workflow uses Java 17, Android SDK setup, Gradle 8.9, and Android Gradle Plugin 8.7.3.

## Important current limitations

This is a launcher/dashboard starter, not yet a full Minecraft client. The switches currently save preferences in the SKY CLIENT app; they do not activate game features. The launcher opens Minecraft but does not inject code into it, modify its renderer, add a button to Minecraft's native pause menu, or guarantee extra FPS.

### Replay Studio

Replay capture/playback is planned, but it needs game-side access to record the relevant player, entity, world-change, and camera data. A launcher screen by itself cannot record a complete Bedrock session. We'll design this as a separate integration milestone rather than claiming it already works.

### Background play vs. background hosting

These are two different features:

- **Background Play** would mean the Minecraft client itself keeps simulating a world or staying connected while you switch apps or lock the screen. Android can pause an app's activity when it loses the foreground, and the operating system may limit or stop background work. A launcher cannot promise that Minecraft continues running this way.
- **Background Hosting** would mean a world/server remains hosted and joinable even when the visible Minecraft client is no longer open. That needs a separate server-side hosting component; it is not achieved just by keeping the launcher process alive.

We can investigate both, but they must be built and tested separately and will have different Android limitations.

## Project details

- Application ID: `com.skyclient.android`
- Minimum Android version: Android 6.0 (API 23)
- Target SDK: 35
- Language: Java
- UI: Android Views/XML (no Jetpack Compose)
