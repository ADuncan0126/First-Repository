---
description: "Compare the Android and iPhone samples, choose a project, and learn how to compare two portraits on a physical device."
icon: mobile-screen
---

# Face Recognition on Android and iOS

Run **Face Recognition** on a physical Android phone or iPhone. Start with the sample for your target platform to verify activation, camera access, and the result before integrating the SDK.

## Choose a mobile project

| Platform | Project | Setup and test |
| --- | --- | --- |
| Android | Face Core or Pro. Choose Pro if you also need face analysis. | [Installation](android/installation.md) · [Licensing](android/licensing-and-activation.md) · [Sample](android/sample-application.md) · [API](android/api-reference.md) |
| iOS | Truverion Face | [Installation](ios/installation.md) · [Licensing](ios/licensing-and-activation.md) · [Sample](ios/sample-application.md) · [API](ios/api-reference.md) |

Use Android Studio and the included Gradle wrapper for Android. Use Xcode and the required native frameworks for iOS. Match the license to the Android application ID or iOS bundle identifier listed in the platform guide.

## Verify on a device

1. Build the sample, open it on a supported phone, and check the SDK status.
2. Enroll one face, run a live comparison, and review the matched profile and similarity score. Use a second person’s capture to exercise the no-match path.
3. Check how the app handles denied camera permission and unusable input. Use the platform’s API reference to map the sample flow to your integration.

See [Platform Compatibility](../../../get-started/platform-compatibility.md) for toolchain and device requirements.
