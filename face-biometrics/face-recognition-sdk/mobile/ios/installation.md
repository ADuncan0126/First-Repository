---
description: "Configure Xcode signing, link the required frameworks, and build the Face Recognition sample on an iPhone."
icon: box
---

# Install the Face Recognition SDK on iOS

## Before you begin

Use a Mac with Xcode, a connected physical iPhone, and an Apple development team for signing. Have `facesdk.framework` and the SDK license issued for this project’s bundle identifier ready.

## <i class="fa-box">:box:</i> Prepare the project

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1HOPbmWouaMYUXlz8l_hrYO0oIVhLnQJC/view?usp=drive_link" class="button primary" data-icon="download">Download after approval · Truverion-Face-iOS.zip</a>

1. Extract `Truverion-Face-iOS.zip` on a Mac with Xcode.
2. Place `facesdk.framework` beside `TruverionFace.xcodeproj` in the extracted project root. Obtain the licensed device frameworks separately. The project already references them for linking and embedding.
3. Add the [matching SDK license](licensing-and-activation.md) to the root `license.txt`.
4. Open `TruverionFace.xcodeproj`, select the `FaceDemo` app target, then open **Signing & Capabilities**. Enable **Automatically manage signing** and select your Apple development team.
5. Connect and unlock your iPhone. Enable Developer Mode when required, choose the iPhone in Xcode, and press **⌘R**. Allow camera access when prompted.

## <i class="fa-wrench">:wrench:</i> Check a build or launch failure

| Symptom                              | What to check                                                                                   |
| ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Framework or header missing          | Confirm the expected framework names and paths, and use the matching iOS SDK release.           |
| Framework cannot be loaded           | Verify the iPhone device architecture and the target’s framework embed settings.                |
| Xcode cannot sign or install the app | Check the development team, device registration as applicable, and the app’s bundle identifier. |
| Home screen shows an SDK error       | Follow [Licensing & Activation](licensing-and-activation.md).                                   |

The bridging header accepts `facesdk/facesdk.h` or `facesdk/FaceSDK.h`. If your compatible release uses a different vendor bridging header, use the one supplied with that release.

## Verify the build

1. Confirm the app installs and opens on the iPhone.
2. Check the home screen for **SDK ready**. If activation fails, verify the app target’s bundle identifier and that `license.txt` is included in the app bundle.
3. Run one approved input from the [Sample Application](sample-application.md). Allow camera access if prompted.
