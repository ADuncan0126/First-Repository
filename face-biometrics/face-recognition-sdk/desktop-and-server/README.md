---
icon: server
description: Set up and run Face Recognition on Linux desktops and servers.
---

# Desktop & Server

Run the **Face Recognition** sample on Ubuntu 22.04. Compare two face images and review the similarity score and match result. Use Streamlit to inspect the result visually or FastAPI to test the request and response from a client.

## Start with Linux

| Step | Guide | What to do |
| --- | --- | --- |
| 1. Prepare the host | [Linux installation](linux/installation.md) | Install the dependencies and place the matching native SDK files in the sample directory. |
| 2. Activate the SDK | [Licensing & Activation](linux/licensing-and-activation.md) | Configure the license for the supplied engine build. |
| 3. Run a first test | [Sample Application](linux/sample-application.md) | Start Streamlit or FastAPI and verify that the SDK can process a known-good input. |
| 4. Integrate from a client | [API Reference](linux/api-reference.md) | Check the request format, response fields, and error codes. |

## Verify the workflow

Use an approved same-person pair and a different-person pair. Check that the app handles missing faces separately from a non-match.

See [Performance Overview](../performance-overview.md) for evaluation metrics and latency reporting. For a search across enrolled profiles, see the separate [1:N Face Identification demo](../../../build-a-workflow/implement-1-n-face-identification.md).
