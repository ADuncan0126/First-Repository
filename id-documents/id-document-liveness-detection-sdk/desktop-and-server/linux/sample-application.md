---
description: "Use Streamlit or FastAPI to check document liveness on Linux. Follow the demo and review document liveness results."
icon: play
---

# Document Liveness Demo for Linux

Run **Truverion ID Document Liveness Detection** on Linux with Streamlit or FastAPI.

## Before you begin

Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then open a terminal in the demo directory. Prepare one approved test image with the entire document visible.

## Run the demo

{% tabs %}
{% tab title="Streamlit" icon="browser" %}

```bash
./run_all.sh -s
```

Open the Streamlit URL printed by the launcher. It selects the first free port from 8501 through 8600 unless you set `STREAMLIT_PORT`.

1. Open the local URL printed in the terminal.
2. Upload the document image, run the check, and review the liveness result.

<figure><img src="../../../../.gitbook/assets/4_1.jpg" alt="ID Document Liveness Detection Streamlit demo"><figcaption>ID Document Liveness Detection Streamlit demo.</figcaption></figure>

<figure><img src="../../../../.gitbook/assets/4_2.jpg" alt="ID Document Liveness Detection Streamlit results"><figcaption>Review the document liveness decision and integrity scores.</figcaption></figure>
{% endtab %}

{% tab title="FastAPI" icon="bolt" %}

```bash
./run_all.sh -f
```

Use the server URL printed in the terminal. If the port differs from the default shown below, substitute the port from the launcher. Check `/health`, then send the test request from another terminal.

```bash
curl -sS http://127.0.0.1:9000/health
curl -sS http://127.0.0.1:9000/api/v1/check -F 'image=@document-front.jpg'
```

Replace the image filenames with your local files. To use Postman, send the same request as multipart form data and set each upload field’s type to **File**.

<figure><img src="../../../../.gitbook/assets/4_3.jpg" alt="ID Document Liveness Detection FastAPI demo"><figcaption>Check the service status, then send a test request to the demo API.</figcaption></figure>
{% endtab %}
{% endtabs %}

## Check the result

Read `result` and the individual `scores`. If the service returns a processing error, check the image format and size and confirm SDK readiness.

A health response helps diagnose startup. The sample request confirms that the service can process an image. See the [API reference](api-reference.md) for response examples and error codes.
