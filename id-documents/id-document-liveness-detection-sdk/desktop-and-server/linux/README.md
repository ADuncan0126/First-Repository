---
description: "Set up the Linux sample to check document liveness and review document liveness results before integrating the SDK."
icon: terminal
---

# ID Document Liveness Detection SDK for Linux

Assess one document image for signs of a presentation attack. Run **Truverion ID Document Liveness Detection** in Streamlit to inspect results, or use FastAPI to test the integration from a client.

## Inputs and results

| Stage | What the demo uses |
| --- | --- |
| Input | One document image submitted as an upload or Base64 JSON. |
| Result | A liveness result with integrity scores for screen replay, portrait replacement, and printed copies. |

Review the decision and individual scores together. Apply any additional document validation required by your workflow.

## Host setup

Use **Ubuntu 22.04 LTS** for the documented setup. The demo’s reference host recommendation is 8 CPU cores, 8 GB RAM, and 8 GB storage. Check the native SDK package for architecture and runtime requirements.

## Run a first check

1. [Install the demo](installation.md) and add the required native SDK files.
2. [Activate the SDK](licensing-and-activation.md) with the license for that build.
3. [Run the sample](sample-application.md) with an approved test image and confirm you get the expected result.
4. Use the [API Reference](api-reference.md) to check request fields, example responses, and errors.

## Evaluate performance

Record cold-start and warm processing separately. Include the image resize settings and whether the timing includes worker startup. See [Performance Overview](../../performance-overview.md) for a repeatable test protocol.
