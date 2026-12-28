---
description: "Match the Face Recognition license to your iOS bundle ID, activate the SDK, and troubleshoot initialization errors."
icon: key
---

# Face Recognition License Activation on iOS

Use the license issued for your **iOS app identifier and SDK build**. Complete [Installation](installation.md) so the project has the matching native SDK files.

## Check the app identifier

`tech.truverion.face.ios`

In Xcode, select the app target and check its bundle identifier under **Signing & Capabilities**. If you build under a different identifier, request a license for that identifier.

## Add the license

1. Put the issued value in `license.txt` beside `TruverionFace.xcodeproj`.
2. In Xcode, check that `license.txt` is included in the app target’s **Copy Bundle Resources** build phase.
3. Rebuild and run on a physical iPhone.

## Verify activation

Check the home screen for **SDK ready**. Run a known-good input using the [Sample Application](sample-application.md) to confirm that the engine can process it.

At startup, the app reads `license.txt` from `Bundle.main`, calls `FaceSDK.setActivation(license)`, and initializes the engine after activation succeeds. See the [API Reference](api-reference.md) for the call sequence.

## If activation fails

| What you see | What to check |
| --- | --- |
| License missing | Check `license.txt`, confirm the file has a value, and rebuild to include it in the app. |
| License rejected | Compare the bundle identifier with the one on the issued license. Check the SDK release and license validity. |
| Activation succeeds but initialization fails | Check that the matching frameworks are linked and embedded in the app target. |

If the issue persists, send the exact status or error code, app identifier, and SDK version to [Contact & Support](../../../../resources-and-support/contact-and-support.md). Keep the license value and file private.
