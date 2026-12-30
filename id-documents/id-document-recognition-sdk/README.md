---
description: "Extract text and portraits from supported IDs with Truverion’s ID Document Recognition SDK. Explore OCR integration on Linux, Android, and iOS."
icon: id-card
---

# ID Document Recognition SDK

The Truverion ID Document Recognition SDK identifies the document type and uses optical character recognition (OCR) to extract text from supported IDs. Available fields depend on the document and SDK build.

![Capture the document, then read the image, then review extracted fields.](../../.gitbook/assets/id-document-recognition-sdk-workflow.svg)

## What can you do with the OCR result?

Use extracted fields to prefill an onboarding form. For example, if the SDK returns a document number and expiration date, let the user review both before continuing. Leave missing fields blank for review.

OCR can read text from a copy. To check for printed copies or screen replays, use the [ID Document Liveness Detection SDK for Linux](../id-document-liveness-detection-sdk/README.md).

## Choose a platform

| Platform | Setup guide                                                                                                                   | Run the demo                                                            |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Linux    | [Installation](desktop-and-server/linux/installation.md) · [Activation](desktop-and-server/linux/licensing-and-activation.md) | [Streamlit and FastAPI](desktop-and-server/linux/sample-application.md) |
| Android  | [ID Scan setup](mobile/android/)                                                                                              | [Android walkthrough](mobile/android/sample-application.md)             |
| iOS      | [Truverion ID Scan setup](mobile/ios/)                                                                                        | [iPhone walkthrough](mobile/ios/sample-application.md)                  |

## Integrate and evaluate

If your SDK build returns a portrait, follow [Match a Selfie to an ID Portrait](../../build-a-workflow/match-a-selfie-to-an-id-portrait.md) to compare it with a face capture.

* [Linux API Reference](desktop-and-server/linux/api-reference.md) gives request fields, example responses, and common errors.
* [Performance Overview](performance-overview.md) explains how to measure results with your SDK build and representative test inputs.

[ID Document Recognition Linux demo on GitHub](https://github.com/Truverion/Truverion-ID-Document-Recognition-Demo#download-the-demo) · [Request demo access](../../resources-and-support/demos-and-downloads.md#request-demo-access) · [ID Recognition SDK details](https://truverion.tech/id-document-recognition-sdk/)
