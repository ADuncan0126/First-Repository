---
icon: compass
description: Choose a Truverion SDK by capability and find the documented Linux, Android, or iOS sample.
---

# Choose an SDK

Choose the check your application needs, then open the sample for your platform. For workflows that require more than one check, use each SDK result as a separate input to your application’s decision.

## Compare SDKs by platform

<figure><img src="../.gitbook/assets/truverion-sdk-capabilities-map.svg" alt="Face captures and ID document images each have separate recognition and liveness checks."><figcaption></figcaption></figure>

| SDK | What it does | Linux | Android | iOS |
| --- | --- | --- | --- | --- |
| [Face Recognition](../face-biometrics/face-recognition-sdk/README.md) | Compare two faces | [Linux sample](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md) | [Core and Pro](../face-biometrics/face-recognition-sdk/mobile/android/sample-application.md) | [Truverion Face](../face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md) |
| [Face Liveness Detection](../face-biometrics/face-liveness-detection-sdk/README.md) | Check whether a face capture appears live | [Linux sample](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) | [Core and Pro](../face-biometrics/face-liveness-detection-sdk/mobile/android/sample-application.md) | [Truverion Face](../face-biometrics/face-liveness-detection-sdk/mobile/ios/sample-application.md) |
| [ID Recognition](../id-documents/id-document-recognition-sdk/README.md) | Classify a document and extract supported fields | [Linux sample](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md) | [ID Scan](../id-documents/id-document-recognition-sdk/mobile/android/sample-application.md) | [Truverion ID Scan](../id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md) |
| [ID Liveness Detection](../id-documents/id-document-liveness-detection-sdk/README.md) | Assess a document image for signs of a presentation attack | [Linux sample](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) | — | — |

A dash means a demo guide is currently unavailable for that platform.

## Choose a mobile project

| Platform | Project | Choose it for |
| --- | --- | --- |
| iOS | [Truverion Face](../face-biometrics/face-recognition-sdk/mobile/ios/installation.md) | Face enrollment, recognition, and live liveness scoring in one iPhone sample. |
| iOS | [Truverion ID Scan](../id-documents/id-document-recognition-sdk/mobile/ios/installation.md) | Document recognition from the iPhone camera or Photos. |
| Android | [Face Core and Pro](../face-biometrics/face-recognition-sdk/mobile/android/installation.md) | Both editions support enrollment, recognition, and liveness. Pro also includes face analysis. |
| Android | [ID Scan](../id-documents/id-document-recognition-sdk/mobile/android/installation.md) | Document recognition from the camera or a selected photo. |

Use Xcode and a physical iPhone for the iOS samples. Each iOS project requires compatible frameworks and a license for its bundle ID. Android Core and Pro each require a license for their own application ID.

## Combine checks in a workflow

- [Match a Selfie to an ID Portrait](../build-a-workflow/match-a-selfie-to-an-id-portrait.md) uses document recognition to obtain the portrait when available and face recognition to compare it with a selfie. Add liveness checks according to your workflow.
- [Implement 1:N Face Identification](../build-a-workflow/implement-1-n-face-identification.md) uses the Linux gallery demo to find candidates among enrolled profiles.

Check [Platform Compatibility](platform-compatibility.md) for build tools and device requirements, then open [Demos & Downloads](../resources-and-support/demos-and-downloads.md) to get the sample and license instructions.
