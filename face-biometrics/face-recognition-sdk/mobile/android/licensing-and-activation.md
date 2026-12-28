---
description: "Match the Face Recognition license to your Android application ID, activate the SDK, and troubleshoot initialization errors."
icon: key
---

# Face Recognition License Activation on Android

Use the license issued for your **Android app identifier and SDK build**. Complete [Installation](installation.md) so the project has the matching native SDK files.

## Check the app identifier

| Edition | Application ID |
| --- | --- |
| Face Core | `tech.truverion.face.core` |
| Face Pro | `tech.truverion.face.pro` |

Open the app module’s Gradle file and check `applicationId`. Both editions use the source namespace `tech.truverion.face`. Request the license using the edition’s application ID. If you build under a different identifier, request a license for that identifier.

## Add the license

1. Save the issued value as `app/src/main/assets/license`. Use the filename `license` with no extension.
2. Confirm the file is in the app module’s `src/main/assets` directory.
3. Rebuild and run on a physical Android phone.

## Verify activation

Check the home screen for **SDK ready**. Run a known-good input using the [Sample Application](sample-application.md) to confirm that the engine can process it.

At startup, the app reads the license from its bundled assets, calls `FaceSDK.setActivation(license)`, and initializes the engine after activation succeeds. See the [API Reference](api-reference.md) for the call sequence.

## If activation fails

| What you see | What to check |
| --- | --- |
| License missing | Check `app/src/main/assets/license`, confirm the file has a value, and rebuild to include it in the app. |
| License rejected | Compare the application ID with the one on the issued license. Check the SDK release and license validity. |
| Activation succeeds but initialization fails | Check the matching AAR, its bundled assets, and the device ABI. |

If the issue persists, send the exact status or error code, app identifier, and SDK version to [Contact & Support](../../../../resources-and-support/contact-and-support.md). Keep the license value and file private.
