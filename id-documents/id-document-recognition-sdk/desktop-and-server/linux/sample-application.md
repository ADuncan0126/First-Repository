---
description: "Use Streamlit or FastAPI to extract ID fields with OCR on Linux. Follow the demo and review extracted fields."
icon: play
---

# ID Recognition Demo for Linux

Run **Truverion ID Document Recognition** on Linux with Streamlit or FastAPI.

## Before you begin

Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then open a terminal in the demo directory. Prepare a sharp image of a supported test document. Keep its edges visible and the text readable.

## Run the demo

{% tabs %}
{% tab title="Streamlit" icon="browser" %}

```bash
./run_all.sh -s
```

1. Open the local URL printed in the terminal.
2. Upload or capture the front. Add the back if needed, then run recognition and review the extracted fields.

<figure><img src="../../../../.gitbook/assets/3_1.jpg" alt="ID Document Recognition Streamlit demo"><figcaption>ID Document Recognition Streamlit demo.</figcaption></figure>

<figure><img src="../../../../.gitbook/assets/3_2.jpg" alt="ID Document Recognition Streamlit results"><figcaption>Check the extracted fields against the test document.</figcaption></figure>
{% endtab %}

{% tab title="FastAPI" icon="bolt" %}

```bash
./run_all.sh -f
```

Use the server URL printed in the terminal. If the port differs from the default shown below, substitute the port from the launcher. Check `/health`, then send the test request from another terminal.

```bash
curl -sS http://127.0.0.1:8000/health
curl -sS http://127.0.0.1:8000/api/read_idcard -F 'image=@document-front.jpg'
```

Replace the image filenames with your local files. To use Postman, send the same request as multipart form data and set each upload field’s type to **File**.

<figure><img src="../../../../.gitbook/assets/3_3.jpg" alt="ID Document Recognition FastAPI demo"><figcaption>Check the service status, then send a test request to the demo API.</figcaption></figure>
{% endtab %}
{% endtabs %}

## Check the result

Read the engine response in `data`. Compare the extracted fields against your test document. If a field is missing, check image quality and whether that field is supported by your SDK release.

A health response helps diagnose startup. The sample request confirms that the service can process an image. See the [API reference](api-reference.md) for response examples and error codes.
