---
description: "Follow the Android SDK calls to extract ID fields with OCR, from activation and image preparation to handling the result."
icon: code
---

# ID Recognition API Reference for Android

## Integration sequence

1. Call `IDSDK.setActivation(license)`, then `IDSDK.init(context)` after activation succeeds. Stop and report the error if either step fails.
2. Prepare a bitmap. For a supported camera frame, use the sample’s `yuv2Bitmap` call.
3. Call `IDSDK.idcardRecognition` with the prepared image.
4. Check the returned document type and display only fields and images the engine provides.

## Calls used by the Android sample

| Call | Role in ID Scan |
| --- | --- |
| `IDSDK.setActivation(license)` | Activates the engine. Continue when the return code is `SDK_SUCCESS`. |
| `IDSDK.init(context)` | Initializes the engine after activation. The sample passes its activity. |
| `IDSDK.yuv2Bitmap(image, width, height, orientation)` | Converts a camera frame to a bitmap. A gallery image can be decoded directly to a bitmap. |
| `IDSDK.idcardRecognition(bitmap)` | Processes one document image. The app parses the SDK response for document information and available images. |

The Kotlin sample imports `com.bio.idsdk.IDSDK`. Handle unknown documents and recognition errors before displaying extracted results. Use the licensed engine’s release reference for the full response schema and supported document types.

## Check the result

| Outcome | Application behavior |
| --- | --- |
| Document type and fields returned | Compare them with a supported test document. Optional fields and portraits may be absent. |
| Unknown document or unreadable input | Offer a new capture and confirm that the SDK release supports the document type. |
| Activation or processing error | Show the error separately from a recognition outcome. |

Use [Sample Application](sample-application.md) to test the sequence on a physical device.
