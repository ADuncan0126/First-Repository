---
description: "Use Streamlit or FastAPI to check face liveness on Linux. Follow the demo and review face liveness scores."
icon: play
---

# Face Liveness Demo for Linux

Run **Truverion Face Liveness Detection** on Linux with Streamlit or FastAPI.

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

<figure><img src="../../../../.gitbook/assets/2_2.jpg" alt="Face Liveness Detection Streamlit results"><figcaption>Review the face liveness decision and score.</figcaption></figure>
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

<figure><img src="../../../../.gitbook/assets/2_3.jpg" alt="Face Liveness Detection FastAPI demo"><figcaption>Check the service status, then send a test request to the demo API.</figcaption></figure>
{% endtab %}
{% endtabs %}

## Check the result

Read `data.result` and `data.liveness_score`. If the score is unavailable, try a clearer capture with one face in frame.

A health response helps diagnose startup. The sample request confirms that the service can process an image. See the [API reference](api-reference.md) for response examples and error codes.
