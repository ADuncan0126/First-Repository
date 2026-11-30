---
icon: compass
---

# Choose an SDK

Start with the decision your application needs to make. Some workflows combine results from two SDKs. A selfie-to-ID flow, for example, can use document recognition to read the document and obtain its portrait when available and face recognition to compare that portrait with the selfie.

| If you need to… | Start with | Sample guides |
| --- | --- | --- |
| Compare two faces | [Face Recognition](../face-biometrics/face-recognition-sdk/README.md) | [Linux](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md) · [Android](../face-biometrics/face-recognition-sdk/mobile/android/sample-application.md) · [iOS](../face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md) |
| Find a face among enrolled profiles | Face Identification (1:N) | [Linux gallery search](../build-a-workflow/implement-1-n-face-identification.md) |
| Evaluate face liveness | [Face Liveness Detection](../face-biometrics/face-liveness-detection-sdk/README.md) | [Linux](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) · [Android](../face-biometrics/face-liveness-detection-sdk/mobile/android/sample-application.md) · [iOS](../face-biometrics/face-liveness-detection-sdk/mobile/ios/sample-application.md) |
| Inspect estimated face attributes | Android Face Pro | [Face analysis](../face-biometrics/face-recognition-sdk/mobile/android/sample-application.md) |
| Classify an ID and read its fields | [ID Document Recognition](../id-documents/id-document-recognition-sdk/README.md) | [Linux](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md) · [Android](../id-documents/id-document-recognition-sdk/mobile/android/sample-application.md) · [iOS](../id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md) |
| Evaluate document liveness | [ID Document Liveness Detection](../id-documents/id-document-liveness-detection-sdk/README.md) | [Linux](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) |

## Android Face Core or Pro

| Demo capability | Core | Pro |
| --- | --- | --- |
| Face enrollment and recognition | Included | Included |
| Face liveness detection | Included | Included |
| Face analysis | — | Included |
| Application ID | `tech.truverion.face.core` | `tech.truverion.face.pro` |

Choose **Core** for enrollment, recognition, and liveness. Choose **Pro** when the workflow also needs face analysis. Each edition requires a license for its own application ID.

Before choosing a package, confirm the target operating system and architecture in [Platform Compatibility](platform-compatibility.md). Test the exact workflow you plan to ship with the licensed SDK build and representative inputs.


Face matching, face liveness, document recognition, and document liveness return separate signals. See the [selfie-to-ID walkthrough](../build-a-workflow/match-a-selfie-to-an-id-portrait.md) for how an application can combine them.
