---
icon: play
---

# Sample Application

Run **Truverion Face Liveness Detection** on Linux with Streamlit or FastAPI.

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1Y_I8enkbjQ1gRm2rn1BrAIdKkf_44xsO/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Liveness-Detection-Demo.zip</a>

## Before you begin

Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then open a terminal in the demo directory. Prepare an approved image with one clear, unobstructed face.

## Run the demo

{% tabs %}
{% tab title="Streamlit" icon="browser" %}

```bash
./run_all.sh -s
```

1. Open the local URL printed in the terminal.
2. Upload the face image or take a photo, then run the check and review its outcome and liveness score.

<figure><img src="../../../../.gitbook/assets/2_1.jpg" alt="Face Liveness Detection Streamlit demo"><figcaption>Face Liveness Detection Streamlit demo.</figcaption></figure>

<figure><img src="../../../../.gitbook/assets/2_2.jpg" alt="Face Liveness Detection demo walkthrough screenshot 2"><figcaption>Face Liveness Detection demo walkthrough screenshot 2.</figcaption></figure>
{% endtab %}

{% tab title="FastAPI" icon="bolt" %}

```bash
./run_all.sh -f
```

The Face Liveness demo defaults to a threshold of `0.70`. The live score must exceed the threshold to pass after the input quality checks.

Use the server URL printed in the terminal. If the port differs from the default shown below, substitute the port from the launcher. Check `/health`, then send the test request from another terminal.

```bash
curl -sS http://127.0.0.1:8000/health
curl -sS http://127.0.0.1:8000/api/check_liveness -F 'image=@selfie.jpg'
```

Replace the image filenames with your local files. To use Postman, send the same request as multipart form data and set each upload field’s type to **File**.

<figure><img src="../../../../.gitbook/assets/2_3.jpg" alt="Face Liveness Detection demo walkthrough screenshot 3"><figcaption>Face Liveness Detection demo walkthrough screenshot 3.</figcaption></figure>
{% endtab %}
{% endtabs %}

## Check the result

Read `data.result` and `data.liveness_score`. If the score is unavailable, try a clearer capture with one face in frame.

A health response helps diagnose startup. The sample request confirms that the service can process an image. See the [API reference](api-reference.md) for response examples and error codes.
