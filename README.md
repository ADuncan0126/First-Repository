---
icon: house
description: Truverion developer documentation for face and ID document SDKs on Linux, Android, and iOS.
layout:
  cover:
    visible: false
---

# About Truverion

<figure><img src="./.gitbook/assets/truverion-centered-cover.png" alt="Truverion logo and mark centered on a bright white and mint cover"><figcaption></figcaption></figure>

Truverion provides SDKs and sample applications for face recognition, liveness detection, and identity document recognition. Integrate them into Android and iOS apps or deploy the Linux samples on a desktop or server.

## What you can build

| Workflow | What the SDK provides |
| --- | --- |
| [Compare a selfie to an ID portrait](build-a-workflow/match-a-selfie-to-an-id-portrait.md) | A similarity score for one face compared with another. Use your matching threshold to decide whether to accept the comparison or send it for review. |
| [Identify a face from enrolled profiles](build-a-workflow/implement-1-n-face-identification.md) | A comparison against multiple enrolled face templates. Use the face identification sample to evaluate 1:N search. |
| Check face liveness | A liveness score from a face capture. Use it alongside face matching when the workflow needs both checks. |
| Read an identity document | A detected document type and extracted fields, depending on the document and capture. |
| Check document liveness | A document liveness result. Use this capability when the workflow requires a separate document liveness check. |

## Start here

1. Open [Choose an SDK](get-started/choose-an-sdk.md) to select the capability and sample for your workflow.
2. Check [Platform Compatibility](get-started/platform-compatibility.md) for the sample's build tools, device requirements, and native SDK dependencies.
3. Find your project under [Demos & Downloads](resources-and-support/demos-and-downloads.md) and run it with your licensed SDK build. Verify activation and test with representative captures before integrating it into your application.


## Explore by platform

| Platform | Start with |
| --- | --- |
| Desktop & Server · Linux | [Linux samples](resources-and-support/demos-and-downloads.md#linux-demos) |
| Mobile · Android | [Face Core and Pro](face-biometrics/face-recognition-sdk/mobile/android/sample-application.md) · [ID Scan](id-documents/id-document-recognition-sdk/mobile/android/sample-application.md) |
| Mobile · iOS | [Truverion Face](face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md) · [Truverion ID Scan](id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md) |

For package access and integration questions, see [Contact & Support](resources-and-support/contact-and-support.md).
