---
description: "Compare a selfie with an ID portrait using Truverion’s Face Recognition SDK. Choose between 1:1 verification and 1:N identification."
icon: user
---

# Face Recognition SDK

The Truverion Face Recognition SDK compares two portraits and returns a similarity score. During onboarding, you can [compare a selfie with an ID portrait](../../build-a-workflow/match-a-selfie-to-an-id-portrait.md) extracted from a document.

![Capture two faces, then compare images, then review similarity.](../../.gitbook/assets/face-recognition-sdk-workflow.svg)

## Face verification or face identification?

- **1:1 verification** compares a selfie with one reference portrait. The Linux demo uses a default match threshold of `0.67`. The score measures similarity and does not represent a probability.
- **1:N identification** searches enrolled profiles for potential matches. Follow the [Linux face identification guide](../../build-a-workflow/implement-1-n-face-identification.md) to set up a gallery.

## Choose a platform

| Platform | Setup guide | Run the demo |
| --- | --- | --- |
| Linux | [Installation](desktop-and-server/linux/installation.md) · [Activation](desktop-and-server/linux/licensing-and-activation.md) | [Streamlit and FastAPI](desktop-and-server/linux/sample-application.md) |
| Android | [Face Core or Pro setup](mobile/android/README.md) | [Android walkthrough](mobile/android/sample-application.md) |
| iOS | [Truverion Face setup](mobile/ios/README.md) | [iPhone walkthrough](mobile/ios/sample-application.md) |

## Integrate and evaluate

A replayed photo can resemble the reference portrait. To check how the selfie was presented, add [face liveness detection](../face-liveness-detection-sdk/README.md).

- [Linux API Reference](desktop-and-server/linux/api-reference.md) gives request fields, example responses, and common errors.
- [Performance Overview](performance-overview.md) explains how to measure results with your SDK build and representative test inputs.

[Face Recognition Linux demo on GitHub](https://github.com/Truverion/Truverion-Face-Recognition-Demo#download-the-demo) · [Request demo access](../../resources-and-support/demos-and-downloads.md#request-demo-access) · [Face Recognition SDK details](https://truverion.tech/face-recognition-sdk/)
