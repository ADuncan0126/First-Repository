---
description: "Follow the iOS walkthrough to scan an ID and check the OCR results on a physical device."
icon: play
---

# ID Recognition Demo for iOS

Run **Truverion ID Scan** on a physical iPhone. Follow [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then check that the home screen reports the SDK is ready.

<figure><img src="../../../../.gitbook/assets/truverion-id-scan-ios-branded-walkthrough.jpg" alt="Four Truverion ID Scan iOS screens in order: Home, Scan a passport card, Scan a driver licence, and Review scan results."><figcaption><p>Truverion ID Scan for iOS. The walkthrough shows the home screen, two sample document captures, and the driver licence scan result.</p></figcaption></figure>

## Capture or select a document

1. **Use the camera or photo picker.** Tap **Open Camera** and allow camera access, or **Choose a photo** to select an image from Photos.
2. **Check image quality.** Use a supported test document. Keep all edges of the front visible and the text in focus. Hold the phone steady and avoid reflections or shadows over the printed fields.
3. **Review the result.** Check the detected document type and compare the extracted fields with the expected values for your test document. Review the portrait if the result includes one.

If the image is only in iCloud Drive, open it in Files and save it to Photos so you can select it in the demo.

## Check common outcomes

| What you see | What to check |
| --- | --- |
| Photo fails to load | Select it again. If it’s stored in iCloud Photos, open it in Photos first so it can download. |
| Document type is unknown | Try a clearer front image and confirm that your SDK release covers the document type. |
| Some fields are missing | Check whether those fields are supported for that document type and readable in the input. Try again with clearer lighting and framing. |

See the [API Reference](api-reference.md) for the SDK calls used by the sample.
