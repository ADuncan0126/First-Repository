---
icon: code
---

# API Reference

Use these calls in the same order as the Android sample. Activate the SDK, initialize it, then process the input only if both steps succeed.

Read the liveness result before comparing the live face with an enrolled template. Handle an unusable capture separately.

## Calls used by the sample

| Call | Role in the face demo |
| --- | --- |
| `FaceSDK.setActivation(license)` | Activates the selected edition. Continue when the return code is `SDK_SUCCESS`. |
| `FaceSDK.init(context.assets)` | Initializes the engine with the Android asset manager. |
| `FaceSDK.yuv2Bitmap(image, width, height, orientation)` | Converts a camera frame to a bitmap. |
| `FaceSDK.faceDetection(bitmap, params)` | Returns face detections. Enable `FaceDetectionParam.check_liveness` in the liveness flow to read the detection’s `liveness` score. |
| `FaceSDK.templateExtraction(bitmap, face)` | Creates a template for a detected face. |
| `FaceSDK.similarityCalculation(template, enrolledTemplate)` | Compares two templates and returns a similarity score. |

Run the [sample walkthrough](sample-application.md) to see the calls in context. Use the supplied SDK release reference for complete signatures and error codes.
