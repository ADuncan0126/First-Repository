---
icon: code
---

# API Reference

Use these calls in the same order as the iOS sample. Activate the SDK, initialize it, then process the input only if both steps succeed.

Pass a decoded document image to recognition. Check that the result contains a supported document type before displaying fields.

## Calls used by the sample

| Call | Purpose |
| --- | --- |
| `IDSDK.setActivation(license)` | Activates the engine with the app’s license. |
| `IDSDK.initSDK()` | Initializes the engine after activation. |
| `IDSDK.idcardRecognition(image)` | Processes a `UIImage` and returns a dictionary. The sample checks the document name and displays supported fields and optional images. |

Run the [sample walkthrough](sample-application.md) to see the calls in context. Use the supplied SDK release reference for complete signatures and error codes.
