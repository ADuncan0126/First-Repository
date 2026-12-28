---
description: "Follow the Android SDK calls to compare two portraits, from activation and image preparation to handling the result."
icon: code
---

# Face Recognition API Reference for Android

## Integration sequence

1. Call `FaceSDK.setActivation(license)`, then `FaceSDK.init(context.assets)` after activation succeeds. Stop and report the error if either step fails.
2. Prepare a bitmap. For a supported camera frame, use the sample’s `yuv2Bitmap` call.
3. Detect one usable face in the enrollment image and extract its template. Repeat for the live capture.
4. Compare the live and enrolled templates with `FaceSDK.similarityCalculation` and apply the matching threshold. In the combined mode, apply the liveness check before comparing.

## Calls used by the Android sample

| Call | Role in the face demo |
| --- | --- |
| `FaceSDK.setActivation(license)` | Activates the selected edition. Continue when the return code is `SDK_SUCCESS`. |
| `FaceSDK.init(context.assets)` | Initializes the engine with the Android asset manager. |
| `FaceSDK.yuv2Bitmap(image, width, height, orientation)` | Converts a camera frame to a bitmap. |
| `FaceSDK.faceDetection(bitmap, params)` | Returns face detections. Enable `FaceDetectionParam.check_liveness` in the liveness flow to read the detection’s `liveness` score. |
| `FaceSDK.templateExtraction(bitmap, face)` | Creates a template for a detected face. |
| `FaceSDK.similarityCalculation(template, enrolledTemplate)` | Compares two templates and returns a similarity score. |

The Kotlin samples import `com.bio.facesdk.FaceSDK` and `com.bio.facesdk.FaceDetectionParam`. Require one usable face for enrollment. The recognition flow compares the captured template with locally enrolled templates. Pro also returns additional face attributes in its analysis flow, including estimated age and head pose.

Use the selected engine’s release reference for additional parameters and return codes.

## Check the result

| Outcome | Application behavior |
| --- | --- |
| Matching profile | Check that it is the profile enrolled for the test. |
| No usable face | Ask for a clearer image with one face in frame. |
| Usable comparison below threshold | Report no match. |
| SDK error | Report the error separately from a match outcome. |

Use [Sample Application](sample-application.md) to test the sequence on a physical device.
