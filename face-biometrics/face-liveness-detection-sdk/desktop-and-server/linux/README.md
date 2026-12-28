---
description: "Set up the Linux sample to check face liveness and review face liveness scores before integrating the SDK."
icon: terminal
---

# Face Liveness Detection SDK for Linux

Assess liveness from a single face image. Run **Truverion Face Liveness Detection** in Streamlit to inspect results, or use FastAPI to test the integration from a client.

## Inputs and results

| Stage | What the demo uses |
| --- | --- |
| Input | One face image submitted as an upload or Base64 JSON. |
| Result | Liveness outcome and score. Face location and head pose may also be returned. |

Face matching is a separate check. If the SDK cannot assess a face, follow your capture and retry policy.

## Host setup

Use **Ubuntu 22.04 LTS** for the documented setup. The demo’s reference host recommendation is 8 CPU cores, 8 GB RAM, and 8 GB storage. Check the native SDK package for architecture and runtime requirements.

## Run a first check

1. [Install the demo](installation.md) and add the required native SDK files.
2. [Activate the SDK](licensing-and-activation.md) with the license for that build.
3. [Run the sample](sample-application.md) with an approved test image and confirm you get the expected result.
4. Use the [API Reference](api-reference.md) to check request fields, example responses, and errors.

## Evaluate performance

The earlier reference listed under 170 ms for single-image inference on an Intel Xeon Gold 5315Y with 8 CPUs and 40 GB RAM. Measure capture, decoding, and upload separately when evaluating a full workflow. See [Performance Overview](../../performance-overview.md) for a repeatable test protocol.
