---
icon: code
---

# API Reference

Use these calls in the same order as the iOS sample. Activate the SDK, initialize it, then process the input only if both steps succeed.

Detect a usable face, extract its template, and compare it with an enrolled template.

## Calls used by the sample

| Call | Purpose |
| --- | --- |
| `FaceSDK.setActivation(license)` | Activates the selected framework. |
| `FaceSDK.initSDK()` | Initializes the engine after activation. |
| `FaceSDK.faceDetection(image)` | Detects faces. The live preview reads the detected face’s `liveness` score. |
| `FaceSDK.templateExtraction(image, faceBox: face)` | Extracts the template used for enrollment and comparison. |
| `FaceSDK.similarityCalculation(template, templates2: reference)` | Compares the live template with a saved template. |

Run the [sample walkthrough](sample-application.md) to see the calls in context. Use the supplied SDK release reference for complete signatures and error codes.
