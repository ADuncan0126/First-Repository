---
icon: play
---

# Sample Application

Follow [Installation](installation.md) and [Licensing & Activation](licensing-and-activation.md), then open **Truverion ID Scan** on a physical iPhone and check for **SDK ready**.

## <i class="fa-camera">:camera:</i> Read a document

1. Tap **Open Camera** and grant camera access, or tap **Choose a photo** to select an image from Photos. If your image is only in iCloud Drive, open it in Files and save it into Photos before selecting it in the demo.
2. Use a sharp, upright photo of the front with all edges visible and readable text. Avoid glare and heavy shadows. Confirm that the engine release covers the document type.
3. Review the detected document type and extracted fields. The result screen shows a document portrait when the SDK returns one.

## <i class="fa-wrench">:wrench:</i> Diagnose photo selection

| Message | What to try |
| --- | --- |
| Could not load the photo | Select the image again. If it is stored in iCloud Photos, open it in Photos first so it can download. |
| ID type not recognized | Try a clearer front photo and confirm the engine supports that document. The app requires a nonempty recognized document name other than `Unknown`. |
