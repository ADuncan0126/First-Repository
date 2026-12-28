---
description: "Set up the Linux sample to compare two portraits and review similarity scores before integrating the SDK."
icon: terminal
---

# Face Recognition SDK for Linux

Compare two face images for 1:1 verification. Run **Truverion Face Recognition** in Streamlit to inspect results, or use FastAPI to test the integration from a client.

## Inputs and results

| Stage | What the demo uses |
| --- | --- |
| Input | Two images with one clear face in each. |
| Result | Comparison outcome, similarity score when available, and optional face detections or features. |

Use the [1:N Face Identification guide](../../../../build-a-workflow/implement-1-n-face-identification.md) if you need to search an enrolled gallery.

## Host setup

Use **Ubuntu 22.04 LTS** for the documented setup. The bundled installer also supports Ubuntu 20.04 with the matching native helper. The demo’s reference host recommendation is 8 CPU cores, 8 GB RAM, and 8 GB storage. Check the native SDK package for architecture and runtime requirements.

## Run a first check

1. [Install the demo](installation.md) and add the required native SDK files.
2. [Activate the SDK](licensing-and-activation.md) with the license for that build.
3. [Run the sample](sample-application.md) with an approved test image and confirm you get the expected result.
4. Use the [API Reference](api-reference.md) to check request fields, example responses, and errors.

## Evaluate performance

The earlier reference listed under 280 ms for single-face template extraction on an Intel Xeon Gold 5315Y with 8 CPUs and 40 GB RAM. That timing covers template extraction. Record end-to-end comparison latency separately. See [Performance Overview](../../performance-overview.md) for a repeatable test protocol.
