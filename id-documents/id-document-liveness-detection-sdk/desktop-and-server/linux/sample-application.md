---
icon: play
---

# Sample Application

Run **Truverion ID Document Liveness Detection** on Linux with Streamlit or FastAPI.

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/10QSh2h9P1b0Eio_-DMZXl0hrYWeax4_M/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-ID-Document-Liveness-Detection-Demo.zip</a>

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

<figure><img src="../../../../.gitbook/assets/4_2.jpg" alt="ID Document Liveness Detection demo walkthrough screenshot 2"><figcaption>ID Document Liveness Detection demo walkthrough screenshot 2.</figcaption></figure>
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

<figure><img src="../../../../.gitbook/assets/4_3.jpg" alt="ID Document Liveness Detection demo walkthrough screenshot 3"><figcaption>ID Document Liveness Detection demo walkthrough screenshot 3.</figcaption></figure>
{% endtab %}
{% endtabs %}

## Check the result

Read `result` and the individual `scores`. If the service returns a processing error, check the image format and size and confirm SDK readiness.

A health response helps diagnose startup. The sample request confirms that the service can process an image. See the [API reference](api-reference.md) for response examples and error codes.
