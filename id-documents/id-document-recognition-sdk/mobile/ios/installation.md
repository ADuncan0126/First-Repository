---
icon: box
---

# Installation

## Before you begin

- A Mac with Xcode and a physical iPhone. The sample app target is set to iOS 13.0. Check the device and OS requirements of your SDK release.
- The project ZIP, `idsdk.framework` and `TTVOCRCore.framework`, and a license for `tech.truverion.id.rec.ios`.

{% embed url="https://drive.google.com/file/d/1_VCdMiw_Dq5LGIptGJpHA0XJkWOGZlhX/view?usp=sharing" %}

## Build and run

1. Extract the ZIP and place `idsdk.framework` and `TTVOCRCore.framework` beside `TruverionIDScan.xcodeproj`.
2. Open `TruverionIDScan.xcodeproj` and select the `IDCardRecognition` target. Under **Signing & Capabilities**, select your team and enable **Automatically manage signing**.
3. [Add your license](licensing-and-activation.md).
4. Connect and unlock your iPhone. Enable Developer Mode if prompted, select the phone in Xcode, and press **⌘R**.

If Xcode reports a missing framework, check its filename and location next to the project. If signing fails, check the team and bundle identifier. When the home screen shows **SDK ready**, open the [sample walkthrough](sample-application.md).
