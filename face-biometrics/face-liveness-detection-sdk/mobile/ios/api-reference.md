---
icon: code
---

# API Reference

## <i class="fa-code">:code:</i> Calls used by the Swift sample

| Call | Purpose |
| --- | --- |
| `FaceSDK.setActivation(license)` | Activates the selected framework. |
| `FaceSDK.initSDK()` | Initializes the engine after activation. |
| `FaceSDK.faceDetection(image)` | Detects faces. The live preview reads the detected face’s `liveness` score. |
| `FaceSDK.templateExtraction(image, faceBox: face)` | Extracts the template used for enrollment and comparison. |
| `FaceSDK.similarityCalculation(template, templates2: reference)` | Compares the live template with a saved template. |

`ViewController.swift` activates the SDK and prepares enrollment data. `CameraViewController.swift` reads the live liveness score, compares templates, and shows the result when both configured thresholds pass. The sample keeps the registered profile name, face crop, and template locally.

Use the supplied framework headers and release documentation for the full API, supported inputs, and error codes. See [Sample Application](sample-application.md) to exercise the call sequence.
