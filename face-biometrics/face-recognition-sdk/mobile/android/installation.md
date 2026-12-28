---
description: "Configure Android Studio and Gradle, add the required SDK files, and build the Face Recognition sample on an Android phone."
icon: box
---

# Install the Face Recognition SDK on Android

## Requirements

* Android Studio with JDK 17 selected as the Gradle JVM.
* Android SDK Platform 33. The sample compiles and targets API 33, with minimum API 24 (Android 7.0).
* A physical ARM Android phone (`arm64-v8a` or `armeabi-v7a`) for camera testing. Enable USB debugging for deployment from Android Studio.
* Network access on first sync for Gradle and dependencies. The project pins Gradle 7.5, Android Gradle Plugin 7.4.1, and Kotlin 1.8.0.

## Get the project

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1wJN5RpoAIHCjyeAUD00BobmMXC_rEkdy/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Android.zip</a>

<a href="https://drive.google.com/file/d/12KYhkFdAGxLn0VFb4DK0FcN-XL4YGWUu/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Pro-Android.zip</a>

Check the ZIP filename in Drive to choose Core or Pro.

## Build and run

1. Extract the project ZIP and open the directory containing `settings.gradle` in Android Studio.
2. Keep the edition’s bundled `libfacesdk/facesdk.aar` in place. The Core and Pro libraries should stay with their respective projects. The camera module uses the bundled `libfotoapparat/fotoapparat-2.7.0.aar`.
3. Add your [license asset](licensing-and-activation.md) and sync Gradle.
4. Select the `app` run configuration and deploy to the connected phone.

### Build a debug APK from the terminal

From the project root, run the command for your development machine:

```bash
# macOS or Linux
./gradlew :app:assembleDebug
```

```bat
rem Windows
gradlew.bat :app:assembleDebug
```

Find the APK under `app/build/outputs/apk/debug/`.

If Gradle 7.5 times out on first sync, check access to the Gradle distribution URL and its redirects, Google Maven, and Maven Central, then retry. Keep the HTTPS wrapper URL so the project works on other machines.

## Integrate the SDK into another project

Add the matching local `libfacesdk` module and declare it in your app dependencies as `implementation project(':libfacesdk')`. Mirror the demo’s camera permission and runtime permission handling if you use live capture, and [activate the SDK](licensing-and-activation.md) before processing inputs.

## Verify the build

1. Confirm the app installs and opens on the phone. If Android Studio does not list the device, unlock the phone and check USB debugging and the device authorization prompt.
2. Check the home screen for **SDK ready**. If the build cannot find the engine, verify the AAR at `libfacesdk/facesdk.aar`. If the app launches but activation fails, verify the license asset path and the exact application ID.
3. Run one approved input from the [Sample Application](sample-application.md). Allow camera access if prompted.
