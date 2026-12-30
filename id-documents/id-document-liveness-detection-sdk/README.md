---
description: "Use Truverion’s ID Document Liveness Detection SDK on Linux to check for screen replays, printed copies, and portrait replacement."
icon: file-shield
---

# ID Document Liveness Detection SDK

The Truverion ID Document Liveness Detection SDK analyzes an ID image for signs of a screen replay, a printed copy, or a replaced portrait. The Linux demo returns a separate integrity score for each check.

![Capture a document, then assess the image, then review the result.](../../.gitbook/assets/id-document-liveness-detection-sdk-workflow.svg)

## How does document liveness differ from OCR?

A camera can capture a clear photo of a passport displayed on a phone. The [ID Document Recognition SDK](../id-document-recognition-sdk/README.md) may read the passport number correctly while the liveness check flags a screen replay.

## How to read the three integrity scores

The Linux demo uses a default threshold of `0.50`. All three scores must meet or exceed it. These example scores produce a `spoof` result.

| Check | Example score | Meets threshold |
| --- | --- | --- |
| Screen replay | 0.32 | No |
| Printed copy | 0.91 | Yes |
| Portrait replacement | 0.88 | Yes |

The two higher scores cannot offset the low screen replay score. A `genuine` result means all three checks passed. It does not prove that an issuing authority created the document.

## Choose a platform

| Platform | Setup guide | Run the demo |
| --- | --- | --- |
| Linux | [Installation](desktop-and-server/linux/installation.md) · [Activation](desktop-and-server/linux/licensing-and-activation.md) | [Streamlit and FastAPI](desktop-and-server/linux/sample-application.md) |

## Integrate and evaluate

For a separate check of the person presenting the ID, follow [Match a Selfie to an ID Portrait](../../build-a-workflow/match-a-selfie-to-an-id-portrait.md).

- [Linux API Reference](desktop-and-server/linux/api-reference.md) gives request fields, example responses, and common errors.
- [Performance Overview](performance-overview.md) explains how to measure results with your SDK build and representative test inputs.

[ID Document Liveness Detection Linux demo on GitHub](https://github.com/Truverion/Truverion-ID-Document-Liveness-Detection-Demo#download-the-demo) · [Request demo access](../../resources-and-support/demos-and-downloads.md#request-demo-access) · [Document Liveness SDK details](https://truverion.tech/id-document-liveness-detection-sdk/)
