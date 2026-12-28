---
description: "Follow the iOS SDK calls to compare two portraits, from activation and image preparation to handling the result."
icon: code
---

# Face Recognition API Reference for iOS

## Integration sequence

1. Call `FaceSDK.setActivation(license)`, then `FaceSDK.initSDK()` after activation succeeds. Stop and report the error if either step fails.
2. Prepare a `UIImage` from the camera or photo library.
3. Detect one usable face in the enrollment image and extract its template. Repeat for the live capture.
4. Compare the live and enrolled templates with `FaceSDK.similarityCalculation` and apply the matching threshold. In the sample’s combined flow, apply the liveness check before comparing.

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
| Matching profile | Check that it is the profile enrolled for the test. |
| No usable face | Ask for a clearer image with one face in frame. |
| Usable comparison below threshold | Report no match. |
| SDK error | Report the error separately from a match outcome. |

Use [Sample Application](sample-application.md) to test the sequence on a physical device.
