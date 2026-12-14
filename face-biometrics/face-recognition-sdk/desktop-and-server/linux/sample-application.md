---
icon: play
---

# Sample Application

Run **Truverion Face Recognition** on Linux with Streamlit or FastAPI.

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1sd7iBvPSXI8rh76HvRJTJ7FPrYtl6djW/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Recognition-Demo.zip</a>

## Before you begin

Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then open a terminal in the demo directory. Prepare two approved images with one clear face in each.

## Run the demo

{% tabs %}
{% tab title="Streamlit" icon="browser" %}

```bash
./run_all.sh -s
```

1. Open the local URL printed in the terminal.
2. Select the reference and comparison images. Run the comparison and check the match result and similarity score.

<figure><img src="../../../../.gitbook/assets/1_1.jpg" alt="Face Recognition Streamlit demo"><figcaption>Face Recognition Streamlit demo.</figcaption></figure>

<figure><img src="../../../../.gitbook/assets/1_2.jpg" alt="Face Recognition demo walkthrough screenshot 2"><figcaption>Face Recognition demo walkthrough screenshot 2.</figcaption></figure>
{% endtab %}

{% tab title="FastAPI" icon="bolt" %}

```bash
./run_all.sh -f
```

Use the server URL printed in the terminal. If the port differs from the default shown below, substitute the port from the launcher. Check `/health`, then send the test request from another terminal.

```bash
curl -sS http://127.0.0.1:8000/health
curl -sS http://127.0.0.1:8000/api/compare_face -F 'image1=@reference.jpg' -F 'image2=@comparison.jpg'
```

Replace the image filenames with your local files. To use Postman, send the same request as multipart form data and set each upload field’s type to **File**.

<figure><img src="../../../../.gitbook/assets/1_3.jpg" alt="Face Recognition demo walkthrough screenshot 3"><figcaption>Face Recognition demo walkthrough screenshot 3.</figcaption></figure>
{% endtab %}
{% endtabs %}

## Check the result

Read `data.result` and `data.similarity` when a score is available. If no score is returned, check that each image contains one usable face.

A health response helps diagnose startup. The sample request confirms that the service can process an image. See the [API reference](api-reference.md) for response examples and error codes.
