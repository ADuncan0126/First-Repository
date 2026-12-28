---
description: "Follow the iOS walkthrough to compare two portraits and interpret similarity scores on a physical device."
icon: play
---

# Face Recognition Demo for iOS

Run **Truverion Face** on a physical iPhone. Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then confirm the app reports that the SDK is ready.

<figure><img src="../../../../.gitbook/assets/truverion-face-ios-branded-walkthrough.jpg" alt="Six Truverion Face iOS screens in order: Home, Register a face, Liveness + recognition, Match result, Failed liveness check, and Registered faces."><figcaption><p>Truverion Face for iOS. Follow the numbered screens from registration through a successful match, a failed liveness check, and registered face management.</p></figcaption></figure>

## Register a face

1. Tap **Open Camera** to take an enrollment photo or **Choose a photo** to select one from Photos.
2. Use one clear, well-lit face. Review the image and retake it if the face is unclear or partly out of frame.
3. Save the profile under a name you can recognize during testing.

## Run recognition

1. Open **Liveness + recognition**. Allow camera access if prompted.
2. Center one face in the preview. In the combined mode, look for the live liveness score when the SDK can assess the face.
3. Complete the capture and review the match result. A successful match identifies the enrolled profile and shows its similarity score. In the combined mode, the liveness check also has to pass.

## Check the result

| What you see                | What to check                                                                                                                 |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| A matching profile          | Confirm it is the profile you enrolled and review the similarity score.                                                       |
| No matching profile         | Check that the reference is enrolled, then try a clearer capture. Use an unenrolled test subject to verify the no-match case. |
| Capture needs to be retried | Return to the camera, improve lighting, and keep one unobstructed face in view.                                               |

Use **Registered faces** to manage the local profiles. See the [API Reference](api-reference.md) for the calls that produce the result.
