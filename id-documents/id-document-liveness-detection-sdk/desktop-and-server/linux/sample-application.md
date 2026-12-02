---
icon: play
---

# Sample Application

Run the Linux demo to check an ID document image and review the liveness result.

<a href="https://drive.google.com/file/d/1h3wTWf0ujf6sJPvcQDIQ97qbwW0CIAlJ/view?usp=sharing" class="button primary">Download the Linux Demo →</a>

<figure><img src="../../../../.gitbook/assets/id-liveness-linux-walkthrough.jpg" alt="Illustrative document upload and liveness result panels"><figcaption>Illustrative mockup with a fictional document. The Streamlit and FastAPI tabs below show the demo workflow.</figcaption></figure>

## Before you begin

Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md). Open a terminal in the demo directory and prepare one approved test image with the whole document visible.

## Run the demo

{% tabs %}
{% tab title="Streamlit" icon="browser" %}
{% code overflow="wrap" %}
```
./run_all.sh -s
```
{% endcode %}

1. Open the Local URL shown in the terminal.
2. Upload a sample ID document image.
3. Run the check and review the liveness result.

<figure><img src="../../../../.gitbook/assets/4_1.jpg" alt="ID Document Liveness Detection Streamlit demo"><figcaption>ID Document Liveness Detection Streamlit demo.</figcaption></figure>

<figure><img src="../../../../.gitbook/assets/4_2.jpg" alt="ID Document Liveness Detection demo walkthrough screenshot 2"><figcaption>ID Document Liveness Detection demo walkthrough screenshot 2.</figcaption></figure>
{% endtab %}

{% tab title="FastAPI" icon="bolt" %}
{% code overflow="wrap" %}
```
./run_all.sh -f
```
{% endcode %}

1. Copy the Server URL shown in the terminal.
2. In Postman, send `POST /process_image` as multipart form data, using the `image` field for the document image.
3. Review the result.

<figure><img src="../../../../.gitbook/assets/4_3.jpg" alt="ID Document Liveness Detection demo walkthrough screenshot 3"><figcaption>ID Document Liveness Detection demo walkthrough screenshot 3.</figcaption></figure>
{% endtab %}
{% endtabs %}

## <i class="fa-circle-check">:circle-check:</i> Check the result

| What you see | What to check |
| --- | --- |
| A liveness result | Review the reported decision and individual integrity scores when available. |
| A spoof result | Review the scores against the threshold and apply your workflow’s retry or review policy. |
| A request or processing error | Check file size and format, then confirm that the service and SDK are ready. |

See the [API reference](api-reference.md) for request fields, score definitions, and error responses.
