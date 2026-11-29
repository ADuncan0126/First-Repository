---
icon: code
---

# API Reference

## <i class="fa-code">:code:</i> Calls used by the Swift sample

| Call | Purpose |
| --- | --- |
| `IDSDK.setActivation(license)` | Activates the engine with the app’s license. |
| `IDSDK.initSDK()` | Initializes the engine after activation. |
| `IDSDK.idcardRecognition(image)` | Processes a `UIImage` and returns a dictionary. The sample checks the document name and displays supported fields and optional images. |

`ViewController.swift` handles activation and photo recognition. `CameraViewController.swift` calls the same recognition method for camera images. `ResultViewController.swift` renders the extracted fields and decodes optional image values. Field coverage depends on the SDK release.

Use the supplied framework headers and release documentation for the full API, supported inputs, and error codes. See [Sample Application](sample-application.md) to exercise the call sequence.
