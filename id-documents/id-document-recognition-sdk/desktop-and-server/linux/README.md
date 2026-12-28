---
description: "Set up the Linux sample to read ID documents and review OCR fields before integrating the SDK."
icon: terminal
---

# ID Document Recognition SDK for Linux

Read supported fields from an identity document image. Run **Truverion ID Document Recognition** in Streamlit to inspect results, or use FastAPI to test the integration from a client.

## Inputs and results

| Stage | What the demo uses |
| --- | --- |
| Input | A front or back image, or both, using the multipart endpoint. The Base64 JSON endpoint requires the primary `image` field. |
| Result | The engine’s recognition payload. Fields depend on the document type, capture quality, and SDK release. |

Compare the returned fields with known values from an approved test document. Check the SDK release for coverage before evaluating an unsupported document type.

## Host setup

Use **Ubuntu 22.04 LTS** for the documented setup. The demo’s reference host recommendation is 8 CPU cores, 8 GB RAM, and 8 GB storage. Check the native SDK package for architecture and runtime requirements.

## Run a first check

1. [Install the demo](installation.md) and add the required native SDK files.
2. [Activate the SDK](licensing-and-activation.md) with the license for that build.
3. [Run the sample](sample-application.md) with an approved test image and confirm you get the expected result.
4. Use the [API Reference](api-reference.md) to check request fields, example responses, and errors.

## Evaluate performance

Measure one-sided and two-sided requests separately. Record image resolution and the engine build with the timing. See [Performance Overview](../../performance-overview.md) for a repeatable test protocol.
