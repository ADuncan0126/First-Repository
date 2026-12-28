---
description: "Follow the iOS walkthrough to check face liveness and interpret face liveness scores on a physical device."
icon: play
---

# Face Liveness Demo for iOS

Use the iOS sample to see how the app checks liveness before comparing a live face with an enrolled profile.

Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md). Launch the app on a physical iPhone and confirm the SDK is ready.

<figure><img src="../../../../.gitbook/assets/truverion-face-ios-branded-walkthrough.jpg" alt="Six Truverion Face iOS screens in order: Home, Register a face, Liveness + recognition, Match result, Failed liveness check, and Registered faces."><figcaption><p>Truverion Face for iOS. Follow the numbered screens from registration through a successful match, a failed liveness check, and registered face management.</p></figcaption></figure>

## Run liveness and recognition

1. **Register a reference face.** Tap **Open Camera** or **Choose a photo**, then review and save one clear face under a name.
2. **Open the combined camera mode.** Choose **Liveness + recognition**, allow camera access if prompted, and center one unobstructed face.
3. **Check the live liveness score.** Wait for the SDK to assess the capture. If the score is unavailable or the check fails, adjust the lighting and framing, then retry.
4. **Check the match result.** Complete the capture and review the returned profile and similarity score. In this mode, the liveness check must pass before a match can succeed.

## Interpret the result

| What you see                          | What it means                                                                                                |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Live liveness score                   | The SDK is assessing the current capture. The liveness threshold governs whether it can proceed to matching. |
| No score or a retry prompt            | The capture may be unsuitable. Keep one face in view and try even lighting before recapturing.               |
| Liveness passes but there is no match | Check whether the person is enrolled and whether the similarity score meets the matching threshold.          |
| Matching profile                      | Confirm the profile is the one you enrolled and review the scores the app displays.                          |

Use **Registered faces** to manage the saved profiles. See the [API Reference](api-reference.md) for the SDK calls used by the sample.
