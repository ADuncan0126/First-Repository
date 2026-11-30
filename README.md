---
icon: house
description: Truverion developer documentation for face and ID document SDKs on Linux, Android, and iOS.
cover: .gitbook/assets/truverion-homepage-cover.webp
coverY: 0
layout:
  cover:
    visible: true
    size: full
---

# About Truverion

<figure><img src=".gitbook/assets/truverion-docs-logo.svg" alt="Truverion" width="320"></figure>

Build identity verification into your app with SDKs for face matching, liveness detection, and identity document recognition. Start with a runnable sample on **Linux, Android, or iOS**, then use the integration guides and API references for your platform.

<a href="get-started/choose-an-sdk.md" class="button primary">Choose an SDK</a> <a href="resources-and-support/demos-and-downloads.md" class="button secondary">Find a demo</a>

## <i class="fa-layer-group">:layer-group:</i> Choose your platform

| Platform | What to run |
| --- | --- |
| **Desktop & Server · Linux** | [Face Recognition](face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md), [Face Liveness](face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md), [ID Document Recognition](id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md), [ID Document Liveness](id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md), or [1:N Face Identification](build-a-workflow/implement-1-n-face-identification.md). Use the Streamlit UI or FastAPI. |
| **Mobile · Android** | [Face Verify and Face Verify &amp; Analyze](face-biometrics/face-recognition-sdk/mobile/android/sample-application.md) for matching and liveness, or [ID Scan](id-documents/id-document-recognition-sdk/mobile/android/sample-application.md) for document recognition. Build with Android Studio. |
| **Mobile · iOS** | [Truverion Face](face-biometrics/face-recognition-sdk/mobile/ios/sample-application.md) for matching and live liveness scoring, or [Truverion ID Scan](id-documents/id-document-recognition-sdk/mobile/ios/sample-application.md) for document recognition. Build with Xcode and run on an iPhone. |

Check [Platform Compatibility](get-started/platform-compatibility.md) for requirements and available samples by SDK.

## <i class="fa-cube">:cube:</i> Explore the SDKs

<table data-card-size="large" data-view="cards"><thead><tr><th>SDK</th><th>What it does</th><th data-hidden data-card-target data-type="content-ref">Guide</th></tr></thead><tbody><tr><td><strong>Face Recognition</strong></td><td>Match two face images or build a gallery search.</td><td><a href="face-biometrics/face-recognition-sdk/README.md">Face Recognition guide</a></td></tr><tr><td><strong>Face Liveness Detection</strong></td><td>Assess liveness from a face image.</td><td><a href="face-biometrics/face-liveness-detection-sdk/README.md">Face Liveness Detection guide</a></td></tr><tr><td><strong>ID Document Recognition</strong></td><td>Read supported fields and extract a portrait when available.</td><td><a href="id-documents/id-document-recognition-sdk/README.md">ID Document Recognition guide</a></td></tr><tr><td><strong>ID Document Liveness Detection</strong></td><td>Assess a document image for signs of presentation attacks.</td><td><a href="id-documents/id-document-liveness-detection-sdk/README.md">ID Document Liveness Detection guide</a></td></tr></tbody></table>

## <i class="fa-code-branch">:code-branch:</i> Build a workflow

- [Match a Selfie to an ID Portrait](build-a-workflow/match-a-selfie-to-an-id-portrait.md) for a 1:1 comparison against a document portrait.
- [Implement 1:N Face Identification](build-a-workflow/implement-1-n-face-identification.md) to enroll reference photos in a PostgreSQL gallery and search with a probe photo.

## <i class="fa-circle-play">:circle-play:</i> Start your integration

1. **Choose an SDK and platform.** Open a sample guide above to check the prerequisites and expected result.
2. **Get the matching package and license.** Use [Demos & Downloads](resources-and-support/demos-and-downloads.md) for package access and setup links.
3. **Run a first test.** Follow the sample guide with an approved test image, then open the API reference for that SDK and platform.

## Get help

<img src=".gitbook/assets/truverion-docs-mark.png" alt="" width="36" height="36"> See [Troubleshooting](resources-and-support/troubleshooting.md) for common setup issues, or [Contact & Support](resources-and-support/contact-and-support.md) for package access, licensing, and integration questions.
