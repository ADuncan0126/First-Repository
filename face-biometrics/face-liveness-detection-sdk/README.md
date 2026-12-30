---
description: "Check a selfie for signs of a printed photo or screen replay with Truverion’s Face Liveness Detection SDK on Linux, Android, and iOS."
icon: shield-halved
---

# Face Liveness Detection SDK

The Truverion Face Liveness Detection SDK checks a single face image for signs of a presentation attack, such as a printed portrait held up to the camera or a photo displayed on another screen.

![Capture one face, then assess liveness, then review the result.](../../.gitbook/assets/face-liveness-detection-sdk-workflow.svg)

## How to interpret a face liveness score

The Linux demo requires a score above the default threshold of `0.70`. A score of `0.70` fails the check. A score of `0.71` passes.

If the service cannot score the image, ask for a clearer selfie. Keep that outcome separate from a detected spoof.

## Choose a platform

| Platform | Setup guide | Run the demo |
| --- | --- | --- |
| Linux | [Installation](desktop-and-server/linux/installation.md) · [Activation](desktop-and-server/linux/licensing-and-activation.md) | [Streamlit and FastAPI](desktop-and-server/linux/sample-application.md) |
| Android | [Face Core or Pro setup](mobile/android/README.md) | [Android walkthrough](mobile/android/sample-application.md) |
| iOS | [Truverion Face setup](mobile/ios/README.md) | [iPhone walkthrough](mobile/ios/sample-application.md) |

## Integrate and evaluate

A passing liveness check does not identify the person. Use the [Face Recognition SDK](../face-recognition-sdk/README.md) for the comparison, or follow the [selfie-to-ID workflow](../../build-a-workflow/match-a-selfie-to-an-id-portrait.md) to combine both checks.

- [Linux API Reference](desktop-and-server/linux/api-reference.md) gives request fields, example responses, and common errors.
- [Performance Overview](performance-overview.md) explains how to measure results with your SDK build and representative test inputs.

[Face Liveness Detection Linux demo on GitHub](https://github.com/Truverion/Truverion-Face-Liveness-Detection-Demo#download-the-demo) · [Request demo access](../../resources-and-support/demos-and-downloads.md#request-demo-access) · [Face Liveness SDK details](https://truverion.tech/face-liveness-detection-sdk/)
