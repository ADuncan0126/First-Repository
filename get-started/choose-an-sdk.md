---
description: >-
  Compare Truverion SDKs for face recognition, liveness detection, and ID
  document verification to find the right solution for your application.
icon: compass
---

# Choose an Identity Verification SDK

Start with the result you need. Recognition tells you how closely faces match or what an ID contains. Liveness checks assess the capture for signs of a presentation attack. Use each result separately when combining checks.

Choose the right SDK based on your application requirements, deployment environment, and identity verification workflow.

## Compare SDKs by platform

<figure><img src="../.gitbook/assets/truverion-sdk-capabilities-map.svg" alt="Face captures and ID document images each have separate recognition and liveness checks."><figcaption></figcaption></figure>

| SDK                                                                                   | What it checks                                    | Sample guides                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Face Recognition](../face-biometrics/face-recognition-sdk/)                          | How closely do two faces match?                   | [Linux](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md) · [Android](../face-biometrics/face-recognition-sdk/mobile/android/sample-application.md) · [iOS](../face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md)                      |
| [Face Liveness Detection](../face-biometrics/face-liveness-detection-sdk/)            | Does the face capture appear live?                | [Linux](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) · [Android](../face-biometrics/face-liveness-detection-sdk/mobile/android/sample-application.md) · [iOS](../face-biometrics/face-liveness-detection-sdk/mobile/ios/sample-application.md) |
| [ID Document Recognition](../id-documents/id-document-recognition-sdk/)               | Which document type and fields can OCR read?      | [Linux](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md) · [Android](../id-documents/id-document-recognition-sdk/mobile/android/sample-application.md) · [iOS](../id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md)          |
| [ID Document Liveness Detection](../id-documents/id-document-liveness-detection-sdk/) | Does the document capture show signs of spoofing? | [Linux](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md)                                                                                                                                                                                       |

The document liveness sample is currently documented for Linux only.

## Choose a mobile project

<table><thead><tr><th width="122">Platform</th><th width="240">Project</th><th>Choose it for</th></tr></thead><tbody><tr><td>Android</td><td><a href="../face-biometrics/face-recognition-sdk/mobile/android/installation.md">Face Core and Pro</a></td><td>Both editions support enrollment, recognition, and liveness. Pro also includes face analysis.</td></tr><tr><td>Android</td><td><a href="../id-documents/id-document-recognition-sdk/mobile/android/installation.md">ID Scan</a></td><td>Document recognition from the camera or a selected photo.</td></tr><tr><td>iOS</td><td><a href="../face-biometrics/face-recognition-sdk/mobile/ios/installation.md">Truverion Face</a></td><td>Face enrollment, recognition, and liveness scoring in one iPhone sample.</td></tr><tr><td>iOS</td><td><a href="../id-documents/id-document-recognition-sdk/mobile/ios/installation.md">Truverion ID Scan</a></td><td>Document recognition from the iPhone camera or Photos.</td></tr></tbody></table>

Android Core and Pro each require a license for their own application ID. Use Xcode and a physical iPhone for the iOS samples. Each iOS project requires compatible frameworks and a license for its bundle ID.

## Combine checks in a workflow

* [Match a Selfie to an ID Portrait](../build-a-workflow/match-a-selfie-to-an-id-portrait.md) uses document recognition to obtain the portrait when available and face recognition to compare it with a selfie. Add liveness checks according to your workflow.
* [Implement 1:N Face Identification](../build-a-workflow/implement-1-n-face-identification.md) uses the Linux gallery demo to find candidates among enrolled profiles.

Check [Platform Compatibility](platform-compatibility.md) for build tools and device requirements, then open [Demos & Downloads](../resources-and-support/demos-and-downloads.md) to get the sample and license instructions.
