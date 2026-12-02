---
icon: code
---

# API Reference

Use these calls in the same order as the Android sample. Activate the SDK, initialize it, then process the input only if both steps succeed.

Pass a decoded document image to recognition. Check that the result contains a supported document type before displaying fields.

## Calls used by the sample

| Call | Role in ID Scan |
| --- | --- |
| `IDSDK.setActivation(license)` | Activates the engine. Continue when the return code is `SDK_SUCCESS`. |
| `IDSDK.init(context)` | Initializes the engine after activation. The sample passes its activity. |
| `IDSDK.yuv2Bitmap(image, width, height, orientation)` | Converts a camera frame to a bitmap. A gallery image can be decoded directly to a bitmap. |
| `IDSDK.idcardRecognition(bitmap)` | Processes one document image. The app parses the SDK response for document information and available images. |

Run the [sample walkthrough](sample-application.md) to see the calls in context. Use the supplied SDK release reference for complete signatures and error codes.
