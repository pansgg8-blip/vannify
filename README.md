# Vannify — Android music player starter

Vannify is a dark-themed Android offline music-player starter built with Kotlin, Jetpack Compose and AndroidX Media3.

## Included in this starter
- Import multiple audio files using Android's system document picker.
- Play imported audio locally with Media3 / ExoPlayer.
- Basic now-playing mini bar and next/play-pause controls.
- Create and remove playlist names (starter UI).
- Dark UI with green accent.

## Open and run
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish.
4. Connect an Android phone with USB debugging enabled, or start an emulator.
5. Press Run.

## Important current limitations
This is a starter source project, not a signed APK. It has not been built or tested on a device in this environment.
The first version keeps imported songs in app memory for the current session; persistent library/database storage, full playlist-to-track assignment, background playback service, lock-screen controls, and robust queue handling are next development steps.

## Cloud / use on another device
Cloud sync needs a backend and user authentication. This project intentionally does not contain Firebase credentials or pretend cloud sync is already active. A production implementation should add Firebase Authentication + Cloud Firestore for playlist metadata, and Firebase Storage (or another authorized file-storage service) for user-owned audio files. On a second device, sign in to the same account and download the audio files for offline playback.

Only upload audio that you own or are authorized to store and share. Vannify does not include a music catalog or bypass streaming-service DRM.
