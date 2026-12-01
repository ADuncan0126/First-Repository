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

| SDK capability | What it enables |
| --- | --- |
| [Face Recognition](face-biometrics/face-recognition-sdk/README.md) | Compare two faces in a 1:1 check, such as [matching a selfie to an ID portrait](build-a-workflow/match-a-selfie-to-an-id-portrait.md), or [search an enrolled gallery](build-a-workflow/implement-1-n-face-identification.md) in a 1:N workflow. |
| [Face Liveness Detection](face-biometrics/face-liveness-detection-sdk/README.md) | Assess liveness from a face capture. Use the result alongside face matching when your workflow requires both checks. |
| [ID Recognition](id-documents/id-document-recognition-sdk/README.md) | Detect the document type and extract supported fields, including the portrait when available. |
| [ID Liveness Detection](id-documents/id-document-liveness-detection-sdk/README.md) | Assess a document image for signs of a presentation attack. |

## Start here

<figure><img src="./.gitbook/assets/truverion-getting-started-flow.svg" alt="Choose a capability, set up its sample, and verify a first run."><figcaption></figcaption></figure>

1. **Select the capability and platform.** Use [Choose an SDK](get-started/choose-an-sdk.md) to identify the checks you need, then review [Platform Compatibility](get-started/platform-compatibility.md) for the sample’s build tools, device requirements, and dependencies.
2. **Set up the sample.** Open [Demos & Downloads](resources-and-support/demos-and-downloads.md), then follow the sample’s installation and activation instructions with the matching SDK package and license.
3. **Verify a first run.** Confirm that the SDK initializes, run the workflow with approved test inputs, and check that the output matches the sample guide. Then use the platform’s API reference to integrate the calls into your application.

## Explore by platform

| Platform | Start with |
| --- | --- |
| Desktop & Server · Linux | [Linux samples](resources-and-support/demos-and-downloads.md#linux-demos) |
| Mobile · Android | [Face Core and Pro](face-biometrics/face-recognition-sdk/mobile/android/sample-application.md) · [ID Scan](id-documents/id-document-recognition-sdk/mobile/android/sample-application.md) |
| Mobile · iOS | [Truverion Face](face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md) · [Truverion ID Scan](id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md) |

For package access and integration questions, see [Contact & Support](resources-and-support/contact-and-support.md).
