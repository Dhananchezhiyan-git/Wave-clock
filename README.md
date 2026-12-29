# Wave Clock — Android APK project

This project wraps the supplied Wave Clock clock/visualizer in a premium Android app.

## Build from your Android phone (no laptop)

This project includes a GitHub Actions cloud build workflow.

1. Download `WaveClockAndroid_Project.zip` to your phone and extract it with Files/ZArchiver.
2. In Chrome, sign in to GitHub and create a **new private repository** named `WaveClock`.
3. Upload the extracted project files and folders to the repository (the `.github/workflows/android.yml` file must be included). If GitHub's mobile upload interface cannot upload folders, use github.dev or GitHub's web editor to add the files while preserving their paths.
4. Open the repository's **Actions** tab. Enable Actions if GitHub asks.
5. Select **Build Wave Clock APK** and tap **Run workflow** (or push to `main` to trigger it).
6. Open the completed workflow run. Under **Artifacts**, download `WaveClock-debug-apk`.
7. Extract the downloaded artifact ZIP. Install `app-debug.apk`. Android may ask you to allow installs from Chrome or your file manager.

## Build with Android Studio

Open this folder in Android Studio and run `gradle assembleDebug` (Gradle 8.9, Java 17). The APK is at `app/build/outputs/apk/debug/app-debug.apk`.

Application ID: `com.waveclock.app`
Minimum Android: Android 6.0 (API 23)
