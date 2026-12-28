---
description: "Find the host or app identifier for your project, request a matching license, and verify activation."
icon: key
---

# SDK Licensing & Activation

Choose the license that matches your **SDK build and demo project**. On mobile, use the exact identifier of the app you will build.

## Request a license

Send [Contact & Support](contact-and-support.md) the project name, edition if applicable, and SDK version if you know it. Include the details for your platform:

- **Linux.** Ubuntu version and CPU architecture. Include the hardware ID printed by `./run_all.sh --hwid` on the machine that will run the demo.
- **Android.** The exact `applicationId` from the app module’s Gradle file.
- **iOS.** The app target’s exact bundle identifier from Xcode.

## Linux

Truverion provides offline licenses for all Linux demos. Save the issued `license.txt` beside `run_all.sh`.

| Demo | Setup |
| --- | --- |
| Truverion Face Recognition | [Activation guide](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion Face Liveness Detection | [Activation guide](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion ID Document Recognition | [Activation guide](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion ID Document Liveness Detection | [Activation guide](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/licensing-and-activation.md) |
| Truverion Face Identification (1:N) | [Gallery demo setup and activation](../build-a-workflow/implement-1-n-face-identification.md) |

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
