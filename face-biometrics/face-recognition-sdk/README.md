---
icon: user
---

# Face Recognition SDK

Compare two face images and get a similarity score when the SDK can process both.

![Capture two faces, then compare images, then review similarity.](../../.gitbook/assets/face-recognition-sdk-workflow.svg)

## Choose a platform

| Platform | Setup guide | Run the demo |
| --- | --- | --- |
| Linux | [Installation](desktop-and-server/linux/installation.md) · [Activation](desktop-and-server/linux/licensing-and-activation.md) | [Streamlit and FastAPI](desktop-and-server/linux/sample-application.md) |
| Android | [Face Core or Pro setup](mobile/android/README.md) | [Android walkthrough](mobile/android/sample-application.md) |
| iOS | [Truverion Face setup](mobile/ios/README.md) | [iPhone walkthrough](mobile/ios/sample-application.md) |

## Integrate and evaluate

Use a 1:1 comparison when you have a reference photo. To search enrolled profiles instead, follow [Implement 1:N Face Identification](../../build-a-workflow/implement-1-n-face-identification.md).

- [Linux API Reference](desktop-and-server/linux/api-reference.md) gives request fields, example responses, and common errors.
- [Performance Overview](performance-overview.md) explains how to measure results with your SDK build and representative test inputs.
