---
description: "Set up the Android sample to check face liveness and review face liveness scores before integrating the SDK."
icon: mobile-screen
---

# Face Liveness Detection SDK for Android

Use **Liveness + recognition** to test a live capture before comparing it with enrolled profiles. The camera shows the liveness score when available, and matching proceeds after the liveness check passes.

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

1. Confirm the SDK is ready and register one face.
2. Open **Liveness + recognition**. Center one face and watch for a liveness score in the preview.
3. Confirm that a clear live capture can proceed to matching. Check that the app prompts for another capture when it cannot get a usable result.

Use the [API Reference](api-reference.md) to trace the sample’s SDK calls. See [Platform Compatibility](../../../../get-started/platform-compatibility.md) for deployment requirements.
