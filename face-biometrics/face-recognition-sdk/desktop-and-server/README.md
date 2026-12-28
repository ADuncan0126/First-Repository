---
description: "Plan an Ubuntu deployment to compare two portraits. Find the Linux setup guide and verify the first result."
icon: server
---

# Face Recognition on Desktop & Server

Run the **Face Recognition** sample on Ubuntu 22.04. Compare two face images and review the similarity score and match result. Use Streamlit to inspect the result visually or FastAPI to test the request and response from a client.

## Start with Linux

<table><thead><tr><th width="218">Step</th><th width="194">Guide</th><th>What to do</th></tr></thead><tbody><tr><td>1. Prepare the host</td><td><a href="linux/installation.md">Linux installation</a></td><td>Install the dependencies and place the matching native SDK files in the sample directory.</td></tr><tr><td>2. Activate the SDK</td><td><a href="linux/licensing-and-activation.md">Licensing &#x26; Activation</a></td><td>Configure the license for the supplied engine build.</td></tr><tr><td>3. Run a first test</td><td><a href="linux/sample-application.md">Sample Application</a></td><td>Start Streamlit or FastAPI and verify that the SDK can process a known-good input.</td></tr><tr><td>4. Integrate from a client</td><td><a href="linux/api-reference.md">API Reference</a></td><td>Check the request format, response fields, and error codes.</td></tr></tbody></table>

## Verify the workflow

Use an approved same-person pair and a different-person pair. Check that the app handles missing faces separately from a non-match.

See [Performance Overview](../performance-overview.md) for evaluation metrics and latency reporting. For a search across enrolled profiles, see the separate [1:N Face Identification demo](../../../build-a-workflow/implement-1-n-face-identification.md).
