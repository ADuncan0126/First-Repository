---
description: >-
  Developer documentation for Truverion identity verification SDKs on Linux,
  Android, and iOS.
icon: house
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Identity Verification SDKs

<figure><img src=".gitbook/assets/truverion-centered-cover.png" alt="Truverion"><figcaption></figcaption></figure>

Use Truverion SDKs to match faces, read ID documents with OCR, and check face or document liveness. Choose a sample below to test the workflow on your own hardware.

For offline or on-premises deployments, check the platform requirements and licensing steps before you begin.

Truverion provides SDKs for face recognition, face liveness detection, ID document recognition, and ID document liveness detection.

Integrate biometric verification and document OCR into your applications with offline processing and on-premises deployment.

[Choose an SDK](get-started/choose-an-sdk.md) · [Platform compatibility](get-started/platform-compatibility.md) · [Demos & downloads](resources-and-support/demos-and-downloads.md)

## What you can build

| SDK                                                                                | Use it to                                                                             |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Face Recognition](face-biometrics/face-recognition-sdk/)                          | Compare two portraits in a 1:1 check or search an enrolled gallery in a 1:N workflow. |
| [Face Liveness Detection](face-biometrics/face-liveness-detection-sdk/)            | Assess liveness during face capture and use the result alongside matching.            |
| [ID Document Recognition](id-documents/id-document-recognition-sdk/)               | Recognize supported identity documents and extract available fields and portraits.    |
| [ID Document Liveness Detection](id-documents/id-document-liveness-detection-sdk/) | Assess a document capture for signs of a presentation attack.                         |

## Explore by platform

<table><thead><tr><th width="225">Platform</th><th>Sample guides</th></tr></thead><tbody><tr><td>Desktop &#x26; Server · Linux</td><td><a href="face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md">Truverion Face Recognition</a><br><a href="face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md">Truverion Face Liveness Detection</a><br><a href="id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md">Truverion ID Document Recognition</a><br><a href="id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md">Truverion ID Document Liveness Detection</a></td></tr><tr><td>Mobile · Android</td><td><a href="face-biometrics/face-recognition-sdk/mobile/android/sample-application.md">Face Core and Pro</a><br><a href="face-biometrics/face-liveness-detection-sdk/mobile/android/sample-application.md">Face liveness</a><br><a href="id-documents/id-document-recognition-sdk/mobile/android/sample-application.md">ID Scan</a></td></tr><tr><td>Mobile · iOS</td><td><a href="face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md">Face Verify</a><br><a href="face-biometrics/face-liveness-detection-sdk/mobile/ios/sample-application.md">Face liveness</a><br><a href="id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md">ID Scan</a></td></tr></tbody></table>

## Start an integration

1. **Select the SDK and platform.** Use [Choose an SDK](get-started/choose-an-sdk.md) and [Platform Compatibility](get-started/platform-compatibility.md) to check the workflow and device requirements.
2. **Set up the sample.** Find the matching project in [Demos & Downloads](resources-and-support/demos-and-downloads.md) and follow the installation and activation instructions. See [License Options](resources-and-support/license-options.md) for activation details.
3. **Run a first check.** Verify that the SDK initializes, try the workflow with approved test inputs, and compare the output with the sample guide before integrating the SDK calls.

## Integration workflows

* [Match a selfie to an ID portrait](build-a-workflow/match-a-selfie-to-an-id-portrait.md)
* [Implement 1:N face identification](build-a-workflow/implement-1-n-face-identification.md)

## Contact & support

For SDK selection, demo access, licensing, or technical issues, see [Contact & Support](resources-and-support/contact-and-support.md). For product information and company updates, visit the [Truverion website](https://truverion.tech) or follow [LinkedIn](https://www.linkedin.com/company/truverion), [Facebook](https://www.facebook.com/truverion), and [X](https://x.com/Truverion).
