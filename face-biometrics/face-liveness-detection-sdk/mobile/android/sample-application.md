---
description: "Follow the Android walkthrough to check face liveness and interpret face liveness scores on a physical device."
icon: play
---

# Face Liveness Demo for Android

Use the Android sample to see how the app checks liveness before comparing a live face with an enrolled profile.

| Edition | Launcher name | Application ID | Workflows |
| --- | --- | --- | --- |
| Core | Face Verify | `tech.truverion.face.core` | Face recognition and liveness-gated recognition |
| Pro | Face Verify & Analyze | `tech.truverion.face.pro` | Core workflows plus face analysis |

Complete [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md). Launch the app on a physical Android phone and confirm the SDK is ready.

<figure><img src="../../../../.gitbook/assets/truverion-face-liveness-android-walkthrough.webp" alt="Two Android screens show the Liveness + Recognition button and a live result labeled Real Face with a liveness score of 0.7965."><figcaption><p>Open Liveness + Recognition from Home, then review the liveness score and matched profile in the camera preview.</p></figcaption></figure>

## Run liveness and recognition

1. **Register a reference face.** Register one clear face using the camera or a selected photo, then save the profile under a name.
2. **Open the combined camera mode.** Choose **Liveness + recognition**, allow camera access if prompted, and center one unobstructed face.
3. **Check the live liveness score.** Wait for the SDK to assess the capture. If the score is unavailable or the check fails, adjust the lighting and framing, then retry.
4. **Check the match result.** Complete the capture and review the returned profile and similarity score. In this mode, the liveness check must pass before a match can succeed.

## Interpret the result

| What you see | What it means |
| --- | --- |
| Live liveness score | The SDK is assessing the current capture. The liveness threshold governs whether it can proceed to matching. |
| No score or a retry prompt | The capture may be unsuitable. Keep one face in view and try even lighting before recapturing. |
| Liveness passes but there is no match | Check whether the person is enrolled and whether the similarity score meets the matching threshold. |
| Matching profile | Confirm the profile is the one you enrolled and review the scores the app displays. |

Both Core and Pro support this combined flow. Pro also provides a separate **Face analysis** mode. See the [API Reference](api-reference.md) for the SDK calls used by the sample.
