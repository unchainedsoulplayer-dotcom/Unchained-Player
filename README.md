# Unchained Soul — Fuga do Abismo

The Android project is in `android/`. It packages the game in the app and
provides a file picker for the player's `.glb` character. The game follows the
mobile reference screens: title, character status, guardian rounds, and refuge.
It includes touch movement, running, attacks, special attacks, enemy encounters,
leveling, saved progress, sound, and vibration.

On the title screen, choose **Carregar personagem / animações GLB**; the same
option is available from the status card. Select the merged GLB, or select
multiple GLBs at once to combine the character and animation clips. Files are
read sequentially to limit peak memory use. Until a character is selected, an
astral wolf placeholder is shown. Guardian visuals are currently game-generated
placeholders. Three.js is loaded from unpkg, so the first launch and gameplay
require an internet connection.

## Build

Install **Android SDK Platform 35** (`platforms;android-35`) and
**Android SDK Build-Tools 35.0.0** (`build-tools;35.0.0`). Java 17 is required.
Open `android/` in Android Studio and build the `app` debug variant. The APK is written to
`android/app/build/outputs/apk/debug/app-debug.apk`.

With Gradle 8.9 installed, the command-line equivalent is:

```sh
gradle --project-dir android assembleDebug
```

Gradle downloads the Android Gradle Plugin 8.7.3 on the first build, so that
build also requires access to Google's Maven repository.
