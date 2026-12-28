---
description: "Plan an Ubuntu deployment to check face liveness. Find the Linux setup guide and verify the first result."
icon: server
---

# Face Liveness on Desktop & Server

Run the **Face Liveness Detection** sample on Ubuntu 22.04. Submit one face image and review the liveness result and score when available. Use Streamlit to inspect the result visually or FastAPI to test the request and response from a client.

## Start with Linux

| Step | Guide | What to do |
| --- | --- | --- |
| 1. Prepare the host | [Linux installation](linux/installation.md) | Install the dependencies and place the matching native SDK files in the sample directory. |
| 2. Activate the SDK | [Licensing & Activation](linux/licensing-and-activation.md) | Configure the license for the supplied engine build. |
| 3. Run a first test | [Sample Application](linux/sample-application.md) | Start Streamlit or FastAPI and verify that the SDK can process a known-good input. |
| 4. Integrate from a client | [API Reference](linux/api-reference.md) | Check the request format, response fields, and error codes. |

## Verify the workflow

Check a clear, approved live capture and a capture that needs to be retaken. Record liveness decisions separately from image quality and processing errors.

See [Performance Overview](../performance-overview.md) for evaluation metrics and latency reporting.
