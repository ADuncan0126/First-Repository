---
icon: key
---

# Licensing & Activation

The sample uses the bundle identifier **`tech.truverion.id.rec.ios`**. Request an iOS SDK license for that exact identifier and engine release.

1. Open the included `license.txt` beside `TruverionIDScan.xcodeproj` and add the issued license.
2. Confirm that `license.txt` is copied into the app target’s bundle resources.
3. Rebuild and launch on the iPhone. The home screen should show **SDK ready**.

The app reads `license.txt` from `Bundle.main`, trims surrounding whitespace, and calls `IDSDK.setActivation(license)`. It calls `IDSDK.initSDK()` after successful activation.

## <i class="fa-key">:key:</i> Diagnose activation

- **License missing.** Check that the file has a value and is included in the app target’s resources.
- **Bundle ID mismatch.** Compare the license’s registered identifier with the app target in Xcode. If you build under a different identifier, obtain a license for it.
- **Activation or initialization error.** Confirm the license validity and framework release. Send the exact status or error code to [Contact & Support](../../../../resources-and-support/contact-and-support.md).

Keep license values out of public repositories, screenshots, and logs.
