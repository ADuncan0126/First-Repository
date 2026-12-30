---
description: "Set up the Android camera for passive face liveness detection, check the liveness score and diagnose capture or matching problems."
icon: box
---

# Install the Face Liveness SDK on Android

The Core and Pro Android samples include passive face liveness detection. If you already installed and activated the [face recognition sample](../../../face-recognition-sdk/mobile/android/installation.md), use the same app and skip to [Test a live capture](#test-a-live-capture).

## Prepare the camera and SDK

Use a physical Android phone with a working camera, Android 7.0 or later (API 24+) and an ARM processor (`arm64-v8a` or `armeabi-v7a`). Enable USB debugging and authorize the development computer on the phone.

## Get the project

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1wJN5RpoAIHCjyeAUD00BobmMXC_rEkdy/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Android.zip</a>

<a href="https://drive.google.com/file/d/12KYhkFdAGxLn0VFb4DK0FcN-XL4YGWUu/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Pro-Android.zip</a>

Choose the download that matches your license. Core uses `tech.truverion.face.core` and Pro uses `tech.truverion.face.pro`. Both support **Liveness + Recognition**.

## Install the camera sample

1. Extract the ZIP and open the folder containing `settings.gradle` in Android Studio. Select JDK 17 as the Gradle JVM and install Android SDK Platform 33.
2. Check for the matching edition's `libfacesdk/facesdk.aar` and the camera library at `libfotoapparat/fotoapparat-2.7.0.aar`. Keep the two modules alongside `app/`.
3. Place the [license](licensing-and-activation.md) at `app/src/main/assets/license` without an extension. Sync with network access for Gradle 7.5, Android Gradle Plugin 7.4.1 and Kotlin 1.8.0.
4. Run the **app** configuration on the phone. Confirm **SDK ready** before testing the camera.

For command-line builds, use the [debug APK instructions](../../../face-recognition-sdk/mobile/android/installation.md#build-a-debug-apk-from-the-terminal) for the same project.

## Test a live capture

1. Register a consenting participant for the combined sample. The saved face provides the reference for the matching step.
2. In **Settings**, note the liveness and matching thresholds separately. Keep them unchanged during this first test.
3. Open **Liveness + Recognition** and grant camera permission. Center one unobstructed face in even light and wait for a liveness score.
4. Check whether the liveness score passes the configured threshold. Only then check whether the app recognizes the enrolled participant.

| Observation | What to check next |
| --- | --- |
| No preview | Check camera permission for the installed edition and reopen the camera. |
| Preview but no score | Keep one face in view, reduce glare and hold the phone steady. A missing score is not a spoof verdict. |
| Liveness check fails | Review the capture conditions and the liveness threshold. Changing the matching threshold will not affect this check. |
| Liveness passes but recognition fails | Check the enrolled reference and similarity score. Passing liveness alone does not establish identity. |

## Enable liveness in your own app

Include the matching `libfacesdk` module, request camera permission at runtime and [activate the SDK](licensing-and-activation.md). Convert the camera frame with the correct orientation. Enable `FaceDetectionParam.check_liveness` before calling `FaceSDK.faceDetection`, then read the detected face's `liveness` score when available.

Handle an unavailable score as a retry. If your workflow also verifies identity, proceed to template comparison only after liveness passes. See the [Android API reference](api-reference.md) and the [camera walkthrough](sample-application.md).
