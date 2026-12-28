---
description: "Read supported identity documents with OCR. Explore field extraction and portrait handling on Linux, Android, and iOS."
icon: id-card
---

# ID Document Recognition SDK

The SDK identifies the document type and extracts supported fields using OCR. If your SDK build returns a portrait, you can also compare it with a selfie.

![Capture the document, then read the image, then review extracted fields.](../../.gitbook/assets/id-document-recognition-sdk-workflow.svg)

## Choose a platform

| Platform | Setup guide                                                                                                                   | Run the demo                                                            |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Linux    | [Installation](desktop-and-server/linux/installation.md) · [Activation](desktop-and-server/linux/licensing-and-activation.md) | [Streamlit and FastAPI](desktop-and-server/linux/sample-application.md) |
| Android  | [ID Scan setup](mobile/android/)                                                                                              | [Android walkthrough](mobile/android/sample-application.md)             |
| iOS      | [Truverion ID Scan setup](mobile/ios/)                                                                                        | [iPhone walkthrough](mobile/ios/sample-application.md)                  |

## Integrate and evaluate

If your workflow compares the portrait with a selfie, follow [Match a Selfie to an ID Portrait](../../build-a-workflow/match-a-selfie-to-an-id-portrait.md).

* [Linux API Reference](desktop-and-server/linux/api-reference.md) gives request fields, example responses, and common errors.
* [Performance Overview](performance-overview.md) explains how to measure results with your SDK build and representative test inputs.

[Request demo access](../../resources-and-support/demos-and-downloads.md#request-demo-access) · [ID Recognition SDK details](https://truverion.tech/id-document-recognition-sdk/)
