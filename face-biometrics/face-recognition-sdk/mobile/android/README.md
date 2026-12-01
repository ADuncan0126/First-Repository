---
icon: mobile-screen
description: Set up and verify the Truverion Face Recognition sample on Android.
---

# Android

## Face Recognition on Android

Register a face from the camera or a photo, then compare a live capture with profiles stored on the device. Android supports face recognition and liveness-gated recognition in both editions.

## Project configuration

| Edition | Launcher name | Application ID | Workflows |
| --- | --- | --- | --- |
| Core | Face Verify | `tech.truverion.face.core` | Face recognition and liveness-gated recognition |
| Pro | Face Verify & Analyze | `tech.truverion.face.pro` | Core workflows plus face analysis |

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
