---
icon: box
---

# Installation

## <i class="fa-box">:box:</i> Prepare the project

{% embed url="https://drive.google.com/file/d/1_VCdMiw_Dq5LGIptGJpHA0XJkWOGZlhX/view?usp=sharing" %}

1. Extract `Truverion-ID-Scan-iOS.zip` on a Mac with Xcode.
2. Place `idsdk.framework` and `TTVOCRCore.framework` beside `TruverionIDScan.xcodeproj` in the extracted project root. Obtain the licensed device frameworks separately. The project already references them for linking and embedding.
3. Add the [matching SDK license](licensing-and-activation.md) to the root `license.txt`.
4. Open `TruverionIDScan.xcodeproj`, select the `IDCardRecognition` app target, then open **Signing & Capabilities**. Enable **Automatically manage signing** and select your Apple development team.
5. Connect and unlock your iPhone. Enable Developer Mode when required, choose the iPhone in Xcode, and press **⌘R**. Allow camera access when prompted.

## <i class="fa-wrench">:wrench:</i> Check a build or launch failure

| Symptom                              | What to check                                                                                   |
| ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Framework or header missing          | Confirm the expected framework names and paths, and use the matching iOS SDK release.           |
| Framework cannot be loaded           | Verify the iPhone device architecture and the target’s framework embed settings.                |
| Xcode cannot sign or install the app | Check the development team, device registration as applicable, and the app’s bundle identifier. |
| Home screen shows an SDK error       | Follow [Licensing & Activation](licensing-and-activation.md).                                   |

The bridging header imports `idsdk/idsdk.h`. Keep both frameworks from the same supplied release.
