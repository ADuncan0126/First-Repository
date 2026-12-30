---
description: "Build the Android face recognition sample, enroll a reference face and verify a match against one or more saved profiles."
icon: box
---

# Install the Face Recognition SDK on Android

Use this guide to confirm that the Android app can recognize an enrolled person. Start with **Face Recognition** so you can test matching independently. To check the camera input for signs of spoofing, follow the [Android liveness guide](../../../face-liveness-detection-sdk/mobile/android/installation.md).

## Requirements

* Android Studio with JDK 17 selected as the Gradle JVM.
* Android SDK Platform 33. The sample compiles and targets API 33, with minimum API 24 (Android 7.0).
* A physical ARM Android phone (`arm64-v8a` or `armeabi-v7a`) for camera testing. Enable USB debugging for deployment from Android Studio.
* Network access on first sync for Gradle and dependencies. The project pins Gradle 7.5, Android Gradle Plugin 7.4.1, and Kotlin 1.8.0.

## Get the project

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1wJN5RpoAIHCjyeAUD00BobmMXC_rEkdy/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Android.zip</a>

<a href="https://drive.google.com/file/d/12KYhkFdAGxLn0VFb4DK0FcN-XL4YGWUu/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Pro-Android.zip</a>

Choose **Core** (`tech.truverion.face.core`) for matching or **Pro** (`tech.truverion.face.pro`) if you also need face analysis. Each edition requires its own license.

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

## Verify recognition on the phone

1. Open the app and confirm **SDK ready**. If activation fails, check that the license at `app/src/main/assets/license` matches the application ID of the installed edition.
2. Register one consenting test participant using **Open Camera** or **Choose a Photo**. Save the profile with a distinctive test name and confirm it appears in **Registered faces**.
3. Open **Face Recognition**, allow camera access and capture a new image of the same person. In **Match details**, compare the returned name and similarity score with the expected profile and the matching threshold in **Settings**.
4. Try a second consenting participant before enrolling them. Check that the app does not assign the first person's name. Then register the second participant and repeat the test with both profiles saved.

### Choose the right comparison for your app

| Task | Reference data | What to verify |
| --- | --- | --- |
| 1:1 verification | One specific reference template | Compare the new capture with that reference and apply the matching threshold. |
| 1:N identification | A collection of registered profiles | Check which profile the app returns and handle the case where no match qualifies. |

A search with one registered profile is a useful first test. For a true 1:1 check, select the intended reference explicitly in your code. See [template extraction and comparison](api-reference.md) for the SDK calls.

If a registered participant gets no match, check the saved reference and recapture in even light before changing the threshold. The [sample walkthrough](sample-application.md) shows the registration and results screens.
