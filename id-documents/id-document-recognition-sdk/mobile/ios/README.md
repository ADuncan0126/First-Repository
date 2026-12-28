---
description: "Set up the iOS sample to read ID documents and review OCR fields before integrating the SDK."
icon: mobile-screen
---

# ID Document Recognition SDK for iOS

Use **Truverion ID Scan** to recognize an identity document from the camera or a selected photo. The result shows the document type and supported fields, including a portrait when available.

## Project configuration

| Project setting | Value |
| --- | --- |
| Archive | `Truverion-ID-Scan-iOS.zip` |
| Xcode project | `TruverionIDScan.xcodeproj` |
| App target | `IDCardRecognition` |
| Bundle identifier | `tech.truverion.id.rec.ios` |
| Required frameworks | `idsdk.framework` and `TTVOCRCore.framework` |
| App target deployment setting | iOS 13.0. Confirm device support with the supplied SDK frameworks. |

Build with Xcode on a Mac, select your signing team, and run on a physical iPhone.

## Set up the sample

1. [Install the project and its dependencies](installation.md).
2. [Add the license and verify activation](licensing-and-activation.md). Use a license issued for the project’s exact bundle identifier.
3. [Run the sample on a physical device](sample-application.md).

## Verify your first run

1. Confirm the home screen reports **SDK ready**.
2. Use a sharp front image of a supported test document. Try both the camera and the photo picker.
3. Check the detected document type and a few known fields. If the type is unknown, use a clearer capture and confirm the SDK release supports the document.

Use the [API Reference](api-reference.md) to trace the sample’s SDK calls. See [Platform Compatibility](../../../../get-started/platform-compatibility.md) for deployment requirements.
