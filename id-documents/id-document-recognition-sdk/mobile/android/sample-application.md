---
description: "Follow the Android walkthrough to scan an ID and check the OCR results on a physical device."
icon: play
---

# ID Recognition Demo for Android

Run **ID Scan** on a physical Android phone. Follow [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then check that the home screen reports the SDK is ready.

The project ZIP contains the demo source. Obtain the licensed `idsdk.aar` and the license for `tech.truverion.id.rec` through your authorized package channel.

<figure><img src="../../../../.gitbook/assets/truverion-id-document-recognition-android-walkthrough.webp" alt="Four Android screens show scan setup, the camera guide, a sample driver licence being read, and the scan results with extracted fields."><figcaption><p>Start a scan, fit the sample document inside the guide, hold steady while the app reads it, then review the recognized document type and extracted fields.</p></figcaption></figure>

## Capture or select a document

1. **Use the camera or photo picker.** Open the camera and allow camera access, or select a document photo from the gallery.
2. **Check image quality.** Use a supported test document. Keep all edges of the front visible and the text in focus. Hold the phone steady and avoid reflections or shadows over the printed fields.
3. **Review the result.** Check the detected document type and compare the extracted fields with the expected values for your test document. Review the portrait if the result includes one.

## Check common outcomes

| What you see | What to check |
| --- | --- |
| Photo fails to load | Select it again. Try a readable local copy of the image. |
| Document type is unknown | Try a clearer front image and confirm that your SDK release covers the document type. |
| Some fields are missing | Check whether those fields are supported for that document type and readable in the input. Try again with clearer lighting and framing. |

See the [API Reference](api-reference.md) for the SDK calls used by the sample.
