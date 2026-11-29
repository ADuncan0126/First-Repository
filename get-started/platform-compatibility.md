---
icon: layer-group
---

# Platform Compatibility

| SDK | Documented Linux demo | Android demo | iOS |
| --- | --- | --- | --- |
| Face Recognition | Ubuntu 22.04 | [Core and Pro](../face-biometrics/face-recognition-sdk/mobile/android/README.md) | [Truverion Face](../face-biometrics/face-recognition-sdk/mobile/ios/README.md) |
| Face Liveness Detection | Ubuntu 22.04 | [Core and Pro](../face-biometrics/face-liveness-detection-sdk/mobile/android/README.md) | [Truverion Face](../face-biometrics/face-liveness-detection-sdk/mobile/ios/README.md) |
| ID Document Recognition | Ubuntu 22.04 | [ID Scan](../id-documents/id-document-recognition-sdk/mobile/android/README.md) | [ID Scan](../id-documents/id-document-recognition-sdk/mobile/ios/README.md) |
| ID Document Liveness Detection | Ubuntu 22.04 | No demo documented | No demo documented |

Android samples target physical ARM devices running Android 7.0 or newer. The face projects use SDK Platform 33, and ID Scan uses SDK Platform 34. ID Scan requires a separate licensed engine.

Use native assets matching the package architecture and operating-system release. Use vendor-compatible OpenSSL libraries for Linux demos. Use the release materials to confirm availability for other integration targets.

## <i class="fa-play">:play:</i> Pick an installation guide

Start from [Demos & Downloads](../resources-and-support/demos-and-downloads.md) to find a sample for the platform and SDK you need. The iOS samples use Xcode and a physical iPhone. Their app targets are set to iOS 13.0. Confirm device support with the licensed frameworks supplied for each project.
