---
icon: layer-group
description: Compare Linux, Android, and iOS sample requirements, native dependencies, and licensing identifiers.
---

# Platform Compatibility

Use this page to check what you need to build and run a Truverion sample. Minimum OS values for mobile are the projects’ deployment settings. Confirm support for your device or host against the native SDK release you received.

<figure><img src="../.gitbook/assets/truverion-platform-setup-map.svg" alt="Linux samples run on an Ubuntu desktop or server, Android uses Android Studio, and iOS uses Xcode and an iPhone."><figcaption></figcaption></figure>

## Compare setup requirements

| Platform | Build or runtime environment | What to prepare |
| --- | --- | --- |
| [Linux](#linux) | Ubuntu 22.04 for the documented demos | Matching native engine, dependencies, and license |
| [Android](#android) | Android Studio, JDK 17, physical ARM phone | Project ZIP, required AARs, and a license for the application ID |
| [iOS](#ios) | Xcode on a Mac and a physical iPhone | Matching frameworks, Apple signing team, and a license for the bundle ID |

## Linux

| Sample | Setup documented in the project |
| --- | --- |
| [Face Recognition](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md) | Ubuntu 22.04 setup. Use the native dependencies documented for your package. |
| [Face Identification](../build-a-workflow/implement-1-n-face-identification.md) | Ubuntu 22.04 on x86-64. Follow the sample's setup for the PostgreSQL-backed workflow. |
| [Face Liveness Detection](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) | Ubuntu 22.04 setup with the sample's matching native helper and Python environment. |
| [ID Document Recognition](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md) | Ubuntu 22.04 setup with the native OCR dependencies specified in the project. |
| [ID Document Liveness Detection](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) | Ubuntu 22.04 setup. Confirm native binaries for your exact release. |

Use the sample's installer and README for dependency installation and license placement. The Linux archives require the corresponding native engine and any accompanying models or dependency files.

## Android

| Sample | Minimum OS in project | Build setup | Application ID |
| --- | --- | --- | --- |
| [Face Core](../face-biometrics/face-recognition-sdk/mobile/android/installation.md) | Android 7.0 · API 24 | Android Studio, JDK 17, SDK Platform 33 | `tech.truverion.face.core` |
| [Face Pro](../face-biometrics/face-recognition-sdk/mobile/android/installation.md) | Android 7.0 · API 24 | Android Studio, JDK 17, SDK Platform 33 | `tech.truverion.face.pro` |
| [ID Recognition](../id-documents/id-document-recognition-sdk/mobile/android/installation.md) | Android 7.0 · API 24 | Android Studio, JDK 17, SDK Platform 34 | `tech.truverion.id.rec` |

Use a physical ARM Android phone for camera tests. The Face projects include ARM64 and ARMv7 native libraries. The ID Recognition project targets those ABIs and requires the licensed `idsdk.aar`. Use the Gradle wrapper included with each project.

## iOS

| Sample | App deployment target | Required frameworks | Bundle ID |
| --- | --- | --- | --- |
| [Truverion Face](../face-biometrics/face-recognition-sdk/mobile/ios/installation.md) | iOS 13.0 | `facesdk.framework` | `tech.truverion.face.ios` |
| [ID Scan](../id-documents/id-document-recognition-sdk/mobile/ios/installation.md) | iOS 13.0 | `idsdk.framework`, `TTVOCRCore.framework` | `tech.truverion.id.rec.ios` |

Build with Xcode on a Mac. Place the SDK frameworks beside the Xcode project, add a license for the app's bundle ID, and select your signing team. Run on a physical iPhone to test the camera and native SDK together.

## Verify your integration

1. **Build on the target platform.** Follow the linked sample guide and record the SDK build, OS, and device or host architecture.
2. **Verify activation.** Check the demo’s SDK status. Compare the license with the engine build and, on mobile, the exact application or bundle ID.
3. **Check the expected output.** Run a known-good input and confirm the result described in the sample guide. Keep the build and SDK versions with your test notes.

For the complete project list and package access, see [Demos & Downloads](../resources-and-support/demos-and-downloads.md).
