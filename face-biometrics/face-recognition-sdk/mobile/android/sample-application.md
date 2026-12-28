---
description: "Follow the Android walkthrough to compare two portraits and interpret similarity scores on a physical device."
icon: play
---

# Face Recognition Demo for Android

Run **Face Core** or **Face Pro** on a physical Android phone. Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then confirm the app reports that the SDK is ready.

<table><thead><tr><th width="76">Edition</th><th width="196">Launcher name</th><th>Application ID</th><th>Workflows</th></tr></thead><tbody><tr><td>Core</td><td>Face Verify</td><td><code>tech.truverion.face.core</code></td><td>Face recognition and liveness-gated recognition</td></tr><tr><td>Pro</td><td>Face Verify &#x26; Analyze</td><td><code>tech.truverion.face.pro</code></td><td>Core workflows plus face analysis</td></tr></tbody></table>

<figure><img src="../../../../.gitbook/assets/truverion-face-recognition-android-walkthrough.webp" alt="Six Truverion Face Recognition Android screens in order: Home, Register a face, Face recognition, Match details, Registered faces, and Settings."><figcaption><p>Truverion Face Recognition for Android. Read left to right across the top row, then the bottom row.</p></figcaption></figure>

## Register a face

1. Open the registration camera or select an enrollment photo.
2. Use one clear, well-lit face. Review the image and retake it if the face is unclear or partly out of frame.
3. Save the profile under a name you can recognize during testing.

## Run recognition

1. Choose **Face recognition** to test matching or **Liveness + recognition** to also check the live capture. Allow camera access if prompted.
2. Center one face in the preview. In the combined mode, look for the live liveness score when the SDK can assess the face.
3. Complete the capture and review the match result. A successful match identifies the enrolled profile and shows its similarity score. In the combined mode, the liveness check also has to pass.

## Check the result

| What you see | What to check |
| --- | --- |
| A matching profile | Confirm it is the profile you enrolled and review the similarity score. |
| No matching profile | Check that the reference is enrolled, then try a clearer capture. Use an unenrolled test subject to verify the no-match case. |
| Capture needs to be retried | Return to the camera, improve lighting, and keep one unobstructed face in view. |

On Pro, use **Face analysis** to inspect the additional face attributes from a camera capture or photo. See the [API Reference](api-reference.md) for the calls that produce the result.
