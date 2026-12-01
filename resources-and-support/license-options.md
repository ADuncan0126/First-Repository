---
icon: key
---

# License Options

Request a license for the SDK build and project you plan to run. Include the platform and the identifier listed below when you contact [Truverion support](contact-and-support.md).

## Linux

| Demo | Online activation variable |
| --- | --- |
| Face Recognition and Face Identification | `FR_LICENSE_KEY` |
| Face Liveness Detection | `FL_LICENSE_KEY` |
| ID Document Recognition and ID Document Liveness Detection | `LICENSE_KEY` |

For offline activation, place the issued `license.txt` in the demo’s project root when the package supports that method. Check the project’s activation guide in [Demos & Downloads](demos-and-downloads.md) for engine-specific behavior.

## Android

| Project | Application ID |
| --- | --- |
| Face Core | `tech.truverion.face.core` |
| Face Pro | `tech.truverion.face.pro` |
| ID Scan | `tech.truverion.id.rec` |

Use the exact `applicationId` in the app module’s Gradle file. Follow the project’s activation guide for license asset placement.

## iOS

| Project | Bundle identifier |
| --- | --- |
| Truverion Face | `tech.truverion.face.ios` |
| Truverion ID Scan | `tech.truverion.id.rec.ios` |

Use the exact bundle identifier of the app target in Xcode. Follow the project’s activation guide for placing `license.txt` in the app bundle.
