---
description: "Set up the Android sample to read ID documents and review OCR fields before integrating the SDK."
icon: mobile-screen
---

# ID Document Recognition SDK for Android

Use **ID Scan** to recognize an identity document from the camera or a selected photo. The result shows the document type and supported fields, including a portrait when available.

## Project configuration

| Project setting | Value |
| --- | --- |
| Sample | ID Scan |
| Application ID | `tech.truverion.id.rec` |
| Build tools | Android Studio, JDK 17, SDK Platform 34 |
| Native library | Licensed `libidsdk/idsdk.aar` supplied separately |

Use a physical ARM phone running Android 7.0 or newer.

## Set up the sample

1. [Install the project and its dependencies](installation.md).
2. [Add the license and verify activation](licensing-and-activation.md). Use a license issued for the project’s exact application ID.
3. [Run the sample on a physical device](sample-application.md).

## Verify your first run

1. Confirm the home screen reports **SDK ready**.
2. Use a sharp front image of a supported test document. Try both the camera and the photo picker.
3. Check the detected document type and a few known fields. If the type is unknown, use a clearer capture and confirm the SDK release supports the document.

Use the [API Reference](api-reference.md) to trace the sample’s SDK calls. See [Platform Compatibility](../../../../get-started/platform-compatibility.md) for deployment requirements.
