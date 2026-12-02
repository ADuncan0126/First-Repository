---
icon: box
---

# Installation

## Before you begin

- Android Studio with JDK 17 selected for Gradle and Android SDK Platform 34.
- A physical ARM phone running Android 7.0 or newer. Enable USB debugging to run the sample from Android Studio.
- The project ZIP and a matching license. Obtain the licensed `idsdk.aar` separately.

Find the project under [Demos & Downloads](../../../../resources-and-support/demos-and-downloads.md).

## Build and run

1. Extract the ZIP and open the folder containing `settings.gradle` in Android Studio.
2. Place the licensed AAR at `libidsdk/idsdk.aar`.
3. [Add your license](licensing-and-activation.md), then sync Gradle using the included wrapper.
4. Connect your phone, select the `app` configuration, and click **Run**.

If Gradle times out during the first sync, check access to the Gradle distribution and Maven repositories, then retry. When the home screen shows **SDK ready**, open the [sample walkthrough](sample-application.md).

## Build from the terminal

From the project root, run `./gradlew :app:assembleDebug` on macOS or Linux, or `gradlew.bat :app:assembleDebug` on Windows. Find the APK in `app/build/outputs/apk/debug/`.

To use the SDK in another project, add the matching local module and declare `implementation project(':libidsdk')` in your app dependencies. Follow the [API reference](api-reference.md) for activation and initialization.
