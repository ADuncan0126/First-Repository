---
icon: key
description: Request and activate the correct Truverion SDK license for Linux, Android, or iOS.
---

# License Options

Choose the license that matches your **SDK build and demo project**. On mobile, use the exact identifier of the app you will build.

## Request a license

Send [Contact & Support](contact-and-support.md) the project name, edition if applicable, and SDK version if you know it. Include the details for your platform:

- **Linux.** Ubuntu version and CPU architecture. If the activation guide asks for a hardware ID, follow that guide to retrieve it.
- **Android.** The exact `applicationId` from the app module’s Gradle file.
- **iOS.** The app target’s exact bundle identifier from Xcode.

## Linux

| Demo | Online activation variable | Setup |
| --- | --- | --- |
| Truverion Face Recognition | `FR_LICENSE_KEY` | [Activation guide](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion Face Liveness Detection | `FL_LICENSE_KEY` | [Activation guide](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion ID Document Recognition | `LICENSE_KEY` | [Activation guide](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion ID Document Liveness Detection | `LICENSE_KEY` | [Activation guide](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion Face Identification (1:N) | `FR_LICENSE_KEY` | [Gallery demo setup and activation](../build-a-workflow/implement-1-n-face-identification.md) |

Set the variable in the terminal that launches the demo. For offline activation, place the issued `license.txt` in the project root when your SDK package supports it.

## Android

| Project | Default application ID | Setup |
| --- | --- | --- |
| Face Core | `tech.truverion.face.core` | [Activation guide](../face-biometrics/face-recognition-sdk/mobile/android/licensing-and-activation.md) |
| Face Pro | `tech.truverion.face.pro` | [Activation guide](../face-biometrics/face-recognition-sdk/mobile/android/licensing-and-activation.md) |
| ID Scan | `tech.truverion.id.rec` | [Activation guide](../id-documents/id-document-recognition-sdk/mobile/android/licensing-and-activation.md) |

Save the license to `app/src/main/assets/license` with no extension, then rebuild and run the app.

## iOS

| Project | Default bundle identifier | Setup |
| --- | --- | --- |
| Truverion Face | `tech.truverion.face.ios` | [Activation guide](../face-biometrics/face-recognition-sdk/mobile/ios/licensing-and-activation.md) |
| Truverion ID Scan | `tech.truverion.id.rec.ios` | [Activation guide](../id-documents/id-document-recognition-sdk/mobile/ios/licensing-and-activation.md) |

Add the issued value to the project’s `license.txt`, confirm Xcode copies it into the app bundle, then rebuild and run the app.

## Verify activation

Check the SDK status on the app’s home screen or through the Linux demo’s readiness check. Run one known-good input to confirm the SDK can process it. If activation fails, see [Troubleshooting](troubleshooting.md). When contacting support, share the status message or error code and keep the license value private.
