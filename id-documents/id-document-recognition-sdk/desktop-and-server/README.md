---
description: "Plan an Ubuntu deployment to extract ID fields with OCR. Find the Linux setup guide and verify the first result."
icon: server
---

# ID Recognition on Desktop & Server

Run the **ID Document Recognition** sample on Ubuntu 22.04. Read a supported identity document and inspect the recognized type and extracted fields. Use Streamlit to inspect the result visually or FastAPI to test the request and response from a client.

## Start with Linux

| Step | Guide | What to do |
| --- | --- | --- |
| 1. Prepare the host | [Linux installation](linux/installation.md) | Install the dependencies and place the matching native SDK files in the sample directory. |
| 2. Activate the SDK | [Licensing & Activation](linux/licensing-and-activation.md) | Configure the license for the supplied engine build. |
| 3. Run a first test | [Sample Application](linux/sample-application.md) | Start Streamlit or FastAPI and verify that the SDK can process a known-good input. |
| 4. Integrate from a client | [API Reference](linux/api-reference.md) | Check the request format, response fields, and error codes. |

## Verify the workflow

Use an approved document type covered by your engine. Compare the result with the expected fields and check the behavior on a blurred or incomplete capture.

See [Performance Overview](../performance-overview.md) for evaluation metrics and latency reporting.
