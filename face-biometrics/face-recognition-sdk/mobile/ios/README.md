---
description: "Set up the iOS sample to compare two portraits and review similarity scores before integrating the SDK."
icon: mobile-screen
---

# Face Recognition SDK for iOS

Register a face from the camera or a photo, then compare a live capture with profiles stored on the device. The iOS sample uses the Liveness + recognition flow.

## Project configuration

<table><thead><tr><th width="322">Project setting</th><th>Value</th></tr></thead><tbody><tr><td>Archive</td><td><code>Truverion-Face-iOS.zip</code></td></tr><tr><td>Xcode project</td><td><code>TruverionFace.xcodeproj</code></td></tr><tr><td>App target</td><td><code>FaceDemo</code></td></tr><tr><td>Bundle identifier</td><td><code>tech.truverion.face.ios</code></td></tr><tr><td>Required frameworks</td><td><code>facesdk.framework</code></td></tr><tr><td>App target deployment setting</td><td>iOS 13.0. Confirm device support with the supplied SDK frameworks.</td></tr></tbody></table>

Build with Xcode on a Mac, select your signing team, and run on a physical iPhone.

## Set up the sample

1. [Install the project and its dependencies](installation.md).
2. [Add the license and verify activation](licensing-and-activation.md). Use a license issued for the project’s exact bundle identifier.
3. [Run the sample on a physical device](sample-application.md).

## Verify your first run

1. Confirm the SDK is ready, then register one clear face from the camera or photo picker.
2. Run **Liveness + recognition** with the enrolled person. Review the returned profile and similarity score.
3. Repeat with an unenrolled test subject and verify that no registered profile is returned.

Use the [API Reference](api-reference.md) to trace the sample’s SDK calls. See [Platform Compatibility](../../../../get-started/platform-compatibility.md) for deployment requirements.
