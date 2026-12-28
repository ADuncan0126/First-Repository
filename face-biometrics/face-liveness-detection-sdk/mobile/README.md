---
description: "Compare the Android and iPhone samples, choose a project, and learn how to check face liveness on a physical device."
icon: mobile-screen
---

# Face Liveness on Android and iOS

Run **Face Liveness Detection** on a physical Android phone or iPhone. Start with the sample for your target platform to verify activation, camera access, and the result before integrating the SDK.

## Choose a mobile project

| Platform | Project | Setup and test |
| --- | --- | --- |
| Android | Face Core or Pro. Choose Pro if you also need face analysis. | [Installation](android/installation.md) · [Licensing](android/licensing-and-activation.md) · [Sample](android/sample-application.md) · [API](android/api-reference.md) |
| iOS | Truverion Face | [Installation](ios/installation.md) · [Licensing](ios/licensing-and-activation.md) · [Sample](ios/sample-application.md) · [API](ios/api-reference.md) |

Use Android Studio and the included Gradle wrapper for Android. Use Xcode and the required native frameworks for iOS. Match the license to the Android application ID or iOS bundle identifier listed in the platform guide.

## Verify on a device

1. Build the sample, open it on a supported phone, and check the SDK status.
2. Enroll a face, then open the liveness and recognition flow. Watch the live liveness score and verify that a matching result requires both the liveness and similarity checks to pass.
3. Check how the app handles denied camera permission and unusable input. Use the platform’s API reference to map the sample flow to your integration.

See [Platform Compatibility](../../../get-started/platform-compatibility.md) for toolchain and device requirements.
