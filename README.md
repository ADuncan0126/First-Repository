---
description: >-
  Truverion developer documentation for face and ID document SDKs on Linux,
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

# About Truverion

<figure><img src=".gitbook/assets/truverion-centered-cover.png" alt="Truverion logo and mark centered on a bright white and mint cover"><figcaption></figcaption></figure>

Truverion provides SDKs and sample applications for face recognition, liveness detection, and identity document recognition. Integrate them into Android and iOS apps or deploy the Linux samples on a desktop or server.

## What you can build

<table><thead><tr><th width="225">SDK capability</th><th>What it enables</th></tr></thead><tbody><tr><td><a href="face-biometrics/face-recognition-sdk/">Face Recognition</a></td><td>Compare two faces in a 1:1 check, such as <a href="build-a-workflow/match-a-selfie-to-an-id-portrait.md">matching a selfie to an ID portrait</a>, or <a href="build-a-workflow/implement-1-n-face-identification.md">search an enrolled gallery</a> in a 1:N workflow.</td></tr><tr><td><a href="face-biometrics/face-liveness-detection-sdk/">Face Liveness Detection</a></td><td>Assess liveness from a face capture. Use the result alongside face matching when your workflow requires both checks.</td></tr><tr><td><a href="id-documents/id-document-recognition-sdk/">ID Recognition</a></td><td>Detect the document type and extract supported fields, including the portrait when available.</td></tr><tr><td><a href="id-documents/id-document-liveness-detection-sdk/">ID Liveness Detection</a></td><td>Assess a document image for signs of a presentation attack.</td></tr></tbody></table>

## Start here

<figure><img src=".gitbook/assets/truverion-getting-started-flow.svg" alt="Choose a capability, set up its sample, and verify a first run."><figcaption></figcaption></figure>

1. **Select the capability and platform.** Use [Choose an SDK](get-started/choose-an-sdk.md) to identify the checks you need, then review [Platform Compatibility](get-started/platform-compatibility.md) for the sample’s build tools, device requirements, and dependencies.
2. **Set up the sample.** Open [Demos & Downloads](resources-and-support/demos-and-downloads.md), then follow the sample’s installation and activation instructions with the matching SDK package and license.
3. **Verify a first run.** Confirm that the SDK initializes, run the workflow with approved test inputs, and check that the output matches the sample guide. Then use the platform’s API reference to integrate the calls into your application.

## Explore by platform

<table><thead><tr><th width="240">Platform</th><th>Start with</th></tr></thead><tbody><tr><td>Desktop &#x26; Server · Linux</td><td><a href="face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md">Truverion Face Recognition</a><br><a href="face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md">Truverion Face Liveness Detection</a><br><a href="id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md">Truverion ID Document Recognition</a><br><a href="id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md">Truverion ID Document Liveness Detection</a></td></tr><tr><td>Mobile · Android</td><td><a href="face-biometrics/face-recognition-sdk/mobile/android/sample-application.md">Face Core and Pro</a> · <a href="id-documents/id-document-recognition-sdk/mobile/android/sample-application.md">ID Scan</a></td></tr><tr><td>Mobile · iOS</td><td><a href="face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md">Truverion Face</a> · <a href="id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md">Truverion ID Scan</a></td></tr></tbody></table>

For package access and integration questions, see [Contact & Support](resources-and-support/contact-and-support.md).
