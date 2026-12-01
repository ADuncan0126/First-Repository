---
description: >-
  Choose a Truverion SDK by capability and find the documented Linux, Android,
  or iOS sample.
icon: compass
---

# Choose an SDK

Choose the check your application needs, then open the sample for your platform. For workflows that require more than one check, use each SDK result as a separate input to your application’s decision.

## Compare SDKs by platform

<figure><img src="../.gitbook/assets/truverion-sdk-capabilities-map.svg" alt="Face captures and ID document images each have separate recognition and liveness checks."><figcaption></figcaption></figure>

<table><thead><tr><th width="134">SDK</th><th>What it does</th><th width="128">Linux</th><th>Android</th><th>iOS</th></tr></thead><tbody><tr><td><a href="../face-biometrics/face-recognition-sdk/">Face Recognition</a></td><td>Compare two faces</td><td><a href="../face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md">Truverion Face Recognition</a></td><td><a href="../face-biometrics/face-recognition-sdk/mobile/android/sample-application.md">Core and Pro</a></td><td><a href="../face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md">Truverion Face</a></td></tr><tr><td><a href="../face-biometrics/face-liveness-detection-sdk/">Face Liveness Detection</a></td><td>Check whether a face capture appears live</td><td><a href="../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md">Truverion Face Liveness Detection</a></td><td><a href="../face-biometrics/face-liveness-detection-sdk/mobile/android/sample-application.md">Core and Pro</a></td><td><a href="../face-biometrics/face-liveness-detection-sdk/mobile/ios/sample-application.md">Truverion Face</a></td></tr><tr><td><a href="../id-documents/id-document-recognition-sdk/">ID Recognition</a></td><td>Classify a document and extract supported fields</td><td><a href="../id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md">Truverion ID Document Recognition</a></td><td><a href="../id-documents/id-document-recognition-sdk/mobile/android/sample-application.md">ID Scan</a></td><td><a href="../id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md">Truverion ID Scan</a></td></tr><tr><td><a href="../id-documents/id-document-liveness-detection-sdk/">ID Liveness Detection</a></td><td>Assess a document image for signs of a presentation attack</td><td><a href="../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md">Truverion ID Document Liveness Detection</a></td><td>—</td><td>—</td></tr></tbody></table>

A dash means a demo guide is currently unavailable for that platform.

## Choose a mobile project

| Platform | Project                                                                                     | Choose it for                                                                                 |
| -------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Android  | [Face Core and Pro](../face-biometrics/face-recognition-sdk/mobile/android/installation.md) | Both editions support enrollment, recognition, and liveness. Pro also includes face analysis. |
| Android  | [ID Scan](../id-documents/id-document-recognition-sdk/mobile/android/installation.md)       | Document recognition from the camera or a selected photo.                                     |
| iOS      | [Truverion Face](../face-biometrics/face-recognition-sdk/mobile/ios/installation.md)        | Face enrollment, recognition, and live liveness scoring in one iPhone sample.                 |
| iOS      | [Truverion ID Scan](../id-documents/id-document-recognition-sdk/mobile/ios/installation.md) | Document recognition from the iPhone camera or Photos.                                        |

Android Core and Pro each require a license for their own application ID. Use Xcode and a physical iPhone for the iOS samples. Each iOS project requires compatible frameworks and a license for its bundle ID. 

## Combine checks in a workflow

* [Match a Selfie to an ID Portrait](../build-a-workflow/match-a-selfie-to-an-id-portrait.md) uses document recognition to obtain the portrait when available and face recognition to compare it with a selfie. Add liveness checks according to your workflow.
* [Implement 1:N Face Identification](../build-a-workflow/implement-1-n-face-identification.md) uses the Linux gallery demo to find candidates among enrolled profiles.

Check [Platform Compatibility](platform-compatibility.md) for build tools and device requirements, then open [Demos & Downloads](../resources-and-support/demos-and-downloads.md) to get the sample and license instructions.
