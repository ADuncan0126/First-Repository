---
description: "Set up the Android sample to compare two portraits and review similarity scores before integrating the SDK."
icon: mobile-screen
---

# Face Recognition SDK for Android

Register a face from the camera or a photo, then compare a live capture with profiles stored on the device. Android supports face recognition and liveness-gated recognition in both editions.

## Project configuration

<table><thead><tr><th width="81">Edition</th><th width="193">Launcher name</th><th>Application ID</th><th>Workflows</th></tr></thead><tbody><tr><td>Core</td><td>Face Verify</td><td><code>tech.truverion.face.core</code></td><td>Face recognition and liveness-gated recognition</td></tr><tr><td>Pro</td><td>Face Verify &#x26; Analyze</td><td><code>tech.truverion.face.pro</code></td><td>Core workflows plus face analysis</td></tr></tbody></table>

Build with Android Studio, JDK 17, and SDK Platform 33. Use a physical ARM phone running Android 7.0 or newer.

## Set up the sample

1. [Install the project and its dependencies](installation.md).
2. [Add the license and verify activation](licensing-and-activation.md). Use a license issued for the project’s exact application ID.
3. [Run the sample on a physical device](sample-application.md).

## Verify your first run

1. Confirm the SDK is ready, then register one clear face from the camera or photo picker.
2. Run the recognition flow with the enrolled person. Review the returned profile and similarity score.
3. Repeat with an unenrolled test subject and verify that no registered profile is returned.

Use the [API Reference](api-reference.md) to trace the sample’s SDK calls. See [Platform Compatibility](../../../../get-started/platform-compatibility.md) for deployment requirements.
