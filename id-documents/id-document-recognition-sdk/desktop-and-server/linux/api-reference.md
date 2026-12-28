---
description: "Send a request to the Linux ID Recognition demo API. Check the input format, response fields, and error handling."
icon: code
---

# ID Recognition API Reference for Linux

Extract data from identity document images.

## <i class="fa-id-card">:id-card:</i> identity document recognition

Submit a front or back image, or both, to read an identity document.

{% hint style="info" %}
**Default limit:** 15MB per image.
{% endhint %}

## <i class="fa-image">:image:</i> File upload

{% code overflow="wrap" %}
```
POST   /api/read_idcard
```
{% endcode %}

Send multipart form data with at least one file. Use `image` for the front and `image2` for the back.

## <i class="fa-code">:code:</i> **Base64 JSON**

{% code overflow="wrap" %}
```
POST   /api/read_idcard_base64
```
{% endcode %}

Send application/json with Base64-encoded `image` (required) and `image2` (optional).

## <i class="fa-brackets-curly">:brackets-curly:</i> Response fields

<table><thead><tr><th width="274">Field</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>status</code></td><td>String</td><td>API response status</td></tr><tr><td><code>data</code></td><td>Object</td><td>SDK response</td></tr></tbody></table>

## <i class="fa-wave-pulse">:wave-pulse:</i> **SDK status**

`Get  /health`            Reports the current SDK status without initializing it. Use `./run_all.sh --check-sdk` to test activation and initialization.

## <i class="fa-triangle-exclamation">:triangle-exclamation:</i> **Errors**

<table><thead><tr><th width="154">HTTP Status</th><th>Description</th></tr></thead><tbody><tr><td><code>400</code></td><td>Invalid input.</td></tr><tr><td><code>413</code></td><td>Image exceeds size limit.</td></tr><tr><td><code>422</code></td><td>Request validation failed.</td></tr><tr><td><code>500</code></td><td>Recognition error.</td></tr><tr><td><code>503</code></td><td>SDK or activation error.</td></tr></tbody></table>

## <i class="fa-link">:link:</i> Additional endpoints

| Operation        | File upload (POST) | Base64 JSON (POST)         |
| ---------------- | ------------------ | -------------------------- |
| Payment card OCR | /api/read\_credit  | /api/read\_credit\_base64  |
| Barcode reading  | /api/read\_barcode | /api/read\_barcode\_base64 |

## <i class="fa-play">:play:</i> Try the API

Start FastAPI from the [sample guide](sample-application.md) and use the URL printed by the launcher. Check service readiness first, then submit an authorized sample. Use a sample document with clear edges and readable text.

## Example request

Start the FastAPI demo, then replace the input filenames with approved local test images. Use the port reported by the launcher if it differs from the default shown here.

```bash
curl -sS http://127.0.0.1:8000/api/read_idcard -F 'image=@document-front.jpg'
```

Read the SDK result in `data`. Returned fields depend on the document and engine.

## Example response

This example illustrates the response shape. Any scores or timings shown are illustrative.

```json
{
  "status": "ok",
  "data": {}
}
```

This example shows the response envelope with engine-specific fields omitted. The keys inside `data` depend on the engine and document. A completed HTTP request does not establish that every expected field was extracted.

[Run the sample](sample-application.md) · [Troubleshoot setup](../../../../resources-and-support/troubleshooting.md#linux)
