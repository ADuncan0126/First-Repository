---
description: "Add face anti-spoofing checks to a capture workflow. Test the face liveness SDK on Linux, Android, or iOS."
icon: shield-halved
---

# Face Liveness Detection SDK

Use this check to assess a face capture before matching it to a reference portrait. A liveness result alone cannot establish identity.

![Capture one face, then assess liveness, then review the result.](../../.gitbook/assets/face-liveness-detection-sdk-workflow.svg)

## Choose a platform

| Platform | Setup guide | Run the demo |
| --- | --- | --- |
| Linux | [Installation](desktop-and-server/linux/installation.md) · [Activation](desktop-and-server/linux/licensing-and-activation.md) | [Streamlit and FastAPI](desktop-and-server/linux/sample-application.md) |
| Android | [Face Core or Pro setup](mobile/android/README.md) | [Android walkthrough](mobile/android/sample-application.md) |
| iOS | [Truverion Face setup](mobile/ios/README.md) | [iPhone walkthrough](mobile/ios/sample-application.md) |

## Integrate and evaluate

Use liveness to assess the capture and recognition to compare identities. See [Match a Selfie to an ID Portrait](../../build-a-workflow/match-a-selfie-to-an-id-portrait.md) for an example that combines checks.

- [Linux API Reference](desktop-and-server/linux/api-reference.md) gives request fields, example responses, and common errors.
- [Performance Overview](performance-overview.md) explains how to measure results with your SDK build and representative test inputs.

[Request demo access](../../resources-and-support/demos-and-downloads.md#request-demo-access) · [Face Liveness SDK details](https://truverion.tech/face-liveness-detection-sdk/)
