---
description: "Follow the iOS SDK calls to check face liveness, from activation and image preparation to handling the result."
icon: code
---

# Face Liveness API Reference for iOS

## Integration sequence

1. Call `FaceSDK.setActivation(license)`, then `FaceSDK.initSDK()` after activation succeeds. Stop and report the error if either step fails.
2. Prepare a `UIImage` from the camera or photo library.
3. Call `FaceSDK.faceDetection` and read the detected face’s `liveness` score when available.
4. Apply the liveness threshold. If the capture passes, extract its template and compare it with the enrolled template using the similarity threshold.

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

## Check the result

| Outcome | Application behavior |
| --- | --- |
| Liveness passes | Continue to matching and check similarity independently. |
| Missing score or liveness fails | Use the sample’s recapture path. |
| Liveness passes but similarity fails | Report no match. Check enrollment before another attempt. |
| SDK error | Report the error separately from a liveness or match outcome. |

Use [Sample Application](sample-application.md) to test the sequence on a physical device.
