---
description: "Follow the iOS SDK calls to extract ID fields with OCR, from activation and image preparation to handling the result."
icon: code
---

# ID Recognition API Reference for iOS

## Integration sequence

1. Call `IDSDK.setActivation(license)`, then `IDSDK.initSDK()` after activation succeeds. Stop and report the error if either step fails.
2. Prepare a `UIImage` from the camera or photo library.
3. Call `IDSDK.idcardRecognition` with the prepared image.
4. Check the returned document type and display only fields and images the engine provides.

## <i class="fa-code">:code:</i> Calls used by the Swift sample

| Call | Purpose |
| --- | --- |
| `IDSDK.setActivation(license)` | Activates the engine with the app’s license. |
| `IDSDK.initSDK()` | Initializes the engine after activation. |
| `IDSDK.idcardRecognition(image)` | Processes a `UIImage` and returns a dictionary. The sample checks the document name and displays supported fields and optional images. |

`ViewController.swift` handles activation and photo recognition. `CameraViewController.swift` calls the same recognition method for camera images. `ResultViewController.swift` renders the extracted fields and decodes optional image values. Field coverage depends on the SDK release.

Use the supplied framework headers and release documentation for the full API, supported inputs, and error codes. See [Sample Application](sample-application.md) to exercise the call sequence.

## Check the result

| Outcome | Application behavior |
| --- | --- |
| Document type and fields returned | Compare them with a supported test document. Optional fields and portraits may be absent. |
| Unknown document or unreadable input | Offer a new capture and confirm that the SDK release supports the document type. |
| Activation or processing error | Show the error separately from a recognition outcome. |

Use [Sample Application](sample-application.md) to test the sequence on a physical device.
