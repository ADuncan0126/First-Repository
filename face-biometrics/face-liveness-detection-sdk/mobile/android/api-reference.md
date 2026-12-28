---
description: "Follow the Android SDK calls to check face liveness, from activation and image preparation to handling the result."
icon: code
---

# Face Liveness API Reference for Android

## Integration sequence

1. Call `FaceSDK.setActivation(license)`, then `FaceSDK.init(context.assets)` after activation succeeds. Stop and report the error if either step fails.
2. Prepare a bitmap. For a supported camera frame, use the sample’s `yuv2Bitmap` call.
3. Enable `FaceDetectionParam.check_liveness`, call `FaceSDK.faceDetection`, and read the detected face’s `liveness` score when available.
4. Apply the liveness threshold. If the capture passes, extract its template and compare it with the enrolled template using the similarity threshold.

## Calls used by the Android sample

| Call | Role in the face demo |
| --- | --- |
| `FaceSDK.setActivation(license)` | Activates the selected edition. Continue when the return code is `SDK_SUCCESS`. |
| `FaceSDK.init(context.assets)` | Initializes the engine with the Android asset manager. |
| `FaceSDK.yuv2Bitmap(image, width, height, orientation)` | Converts a camera frame to a bitmap. |
| `FaceSDK.faceDetection(bitmap, params)` | Returns face detections. Enable `FaceDetectionParam.check_liveness` in the liveness flow to read the detection’s `liveness` score. |
| `FaceSDK.templateExtraction(bitmap, face)` | Creates a template for a detected face. |
| `FaceSDK.similarityCalculation(template, enrolledTemplate)` | Compares two templates and returns a similarity score. |

The Kotlin samples import `com.bio.facesdk.FaceSDK` and `com.bio.facesdk.FaceDetectionParam`. Require one usable face for enrollment. The demo checks the liveness score against its configured threshold before template comparison. Treat recapture, failure to match, and SDK errors as separate outcomes.

Use the selected engine’s release reference for additional parameters and return codes.

## Check the result

| Outcome | Application behavior |
| --- | --- |
| Liveness passes | Continue to matching and check similarity independently. |
| Missing score or liveness fails | Use the sample’s recapture path. |
| Liveness passes but similarity fails | Report no match. Check enrollment before another attempt. |
| SDK error | Report the error separately from a liveness or match outcome. |

Use [Sample Application](sample-application.md) to test the sequence on a physical device.
