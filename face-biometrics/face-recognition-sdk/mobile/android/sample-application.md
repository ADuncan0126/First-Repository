---
icon: play
---

# Sample Application

<table><thead><tr><th width="76">Edition</th><th width="196">Launcher name</th><th>Application ID</th><th>Workflows</th></tr></thead><tbody><tr><td>Core</td><td>Face Verify</td><td><code>tech.truverion.face.core</code></td><td>Face recognition and liveness-gated recognition</td></tr><tr><td>Pro</td><td>Face Verify &#x26; Analyze</td><td><code>tech.truverion.face.pro</code></td><td>Core workflows plus face analysis</td></tr></tbody></table>

Follow [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then launch the app and check the SDK status.

1. Register one face with the registration camera or a selected photo, then save the profile under a name.
2. Choose **Face recognition** to compare the camera input with saved profiles. Choose **Liveness + recognition** to require a passing liveness check before matching.
3. Review the matched profile and similarity score. In the liveness-enabled flow, the preview also shows the liveness score when available.
4. On **Pro**, open **Face analysis** to inspect the additional attributes available from a camera capture or photo.

Obtain the Core or Pro project ZIP through your authorized package channel. Each archive includes its edition’s face engine and requires its own license.

## <i class="fa-arrow-right">:arrow-right:</i> Connect the demo to your integration

Use the API reference to trace which calls produce the result on the demo screen. [API Reference](api-reference.md).
