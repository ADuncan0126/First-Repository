---
description: "Set up the iOS sample to check face liveness and review face liveness scores before integrating the SDK."
icon: mobile-screen
---

# Face Liveness Detection SDK for iOS

Use **Liveness + recognition** to test a live capture before comparing it with enrolled profiles. The camera shows the liveness score when available, and matching proceeds after the liveness check passes.

## Project configuration

| Project setting | Value |
| --- | --- |
| Archive | `Truverion-Face-iOS.zip` |
| Xcode project | `TruverionFace.xcodeproj` |
| App target | `FaceDemo` |
| Bundle identifier | `tech.truverion.face.ios` |
| Required frameworks | `facesdk.framework` |
| App target deployment setting | iOS 13.0. Confirm device support with the supplied SDK frameworks. |

Build with Xcode on a Mac, select your signing team, and run on a physical iPhone.

## Set up the sample

1. [Install the project and its dependencies](installation.md).
2. [Add the license and verify activation](licensing-and-activation.md). Use a license issued for the project’s exact bundle identifier.
3. [Run the sample on a physical device](sample-application.md).

## Verify your first run

1. Confirm the SDK is ready and register one face.
2. Open **Liveness + recognition**. Center one face and watch for a liveness score in the preview.
3. Confirm that a clear live capture can proceed to matching. Check that the app prompts for another capture when it cannot get a usable result.

Use the [API Reference](api-reference.md) to trace the sample’s SDK calls. See [Platform Compatibility](../../../../get-started/platform-compatibility.md) for deployment requirements.
