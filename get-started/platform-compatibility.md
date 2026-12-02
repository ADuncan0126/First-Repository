---
icon: layer-group
---

# Platform Compatibility

Use this page to check what you need to build and run a Truverion sample. Minimum OS values for mobile are the projects’ deployment settings. Confirm support for your device or host against the native SDK release you received.

<figure><img src="../.gitbook/assets/truverion-platform-setup-map.svg" alt="Linux samples run on an Ubuntu desktop or server, Android uses Android Studio, and iOS uses Xcode and an iPhone."><figcaption></figcaption></figure>

## Compare setup requirements

<table><thead><tr><th width="121">Platform</th><th width="274">Build or runtime environment</th><th>What to prepare</th></tr></thead><tbody><tr><td><a href="platform-compatibility.md#linux">Linux</a></td><td>Ubuntu 22.04 for the documented demos</td><td>Matching native engine, dependencies, and license</td></tr><tr><td><a href="platform-compatibility.md#android">Android</a></td><td>Android Studio, JDK 17, physical ARM phone</td><td>Project ZIP, required AARs, and a license for the application ID</td></tr><tr><td><a href="platform-compatibility.md#ios">iOS</a></td><td>Xcode on a Mac and a physical iPhone</td><td>Matching frameworks, Apple signing team, and a license for the bundle ID</td></tr></tbody></table>

## Linux

| Sample                                                                                                                                        | Setup documented in the project                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Truverion Face Recognition](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/sample-application.md)                          | Ubuntu 22.04 is the documented setup. The installer also supports Ubuntu 20.04 with its matching native helper.          |
| [Face Identification](../build-a-workflow/implement-1-n-face-identification.md)                                                               | Ubuntu 22.04 on x86-64. Follow the sample's setup for the PostgreSQL-backed workflow. |
| [Truverion Face Liveness Detection](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/sample-application.md)            | Ubuntu 22.04 setup with the sample's matching native helper and Python environment.   |
| [Truverion ID Document Recognition](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/sample-application.md)               | Ubuntu 22.04 setup with the native OCR dependencies specified in the project.         |
| [Truverion ID Document Liveness Detection](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application.md) | Ubuntu 22.04 setup. Confirm native binaries for your exact release.                   |

Use the sample's installer and README for dependency installation and license placement. The Linux archives require the corresponding native engine and any accompanying models or dependency files.

## Android

<table><thead><tr><th width="134">Sample</th><th width="185">Minimum OS in project</th><th width="203">Build setup</th><th>Application ID</th></tr></thead><tbody><tr><td><a href="../face-biometrics/face-recognition-sdk/mobile/android/installation.md">Face Core</a></td><td>Android 7.0 · API 24</td><td>Android Studio, JDK 17, SDK Platform 33</td><td><code>tech.truverion.face.core</code></td></tr><tr><td><a href="../face-biometrics/face-recognition-sdk/mobile/android/installation.md">Face Pro</a></td><td>Android 7.0 · API 24</td><td>Android Studio, JDK 17, SDK Platform 33</td><td><code>tech.truverion.face.pro</code></td></tr><tr><td><a href="../id-documents/id-document-recognition-sdk/mobile/android/installation.md">ID Recognition</a></td><td>Android 7.0 · API 24</td><td>Android Studio, JDK 17, SDK Platform 34</td><td><code>tech.truverion.id.rec</code></td></tr></tbody></table>

Use a physical ARM Android phone for camera tests. The Face projects include ARM64 and ARMv7 native libraries. The ID Recognition project targets those ABIs and requires the licensed `idsdk.aar`. Use the Gradle wrapper included with each project.

## iOS

<table><thead><tr><th width="137">Sample</th><th width="171">App deployment target</th><th width="199">Required frameworks</th><th>Bundle ID</th></tr></thead><tbody><tr><td><a href="../face-biometrics/face-recognition-sdk/mobile/ios/installation.md">Truverion Face</a></td><td>iOS 13.0</td><td><code>facesdk.framework</code></td><td><code>tech.truverion.face.ios</code></td></tr><tr><td><a href="../id-documents/id-document-recognition-sdk/mobile/ios/installation.md">ID Scan</a></td><td>iOS 13.0</td><td><code>idsdk.framework</code>, <code>TTVOCRCore.framework</code></td><td><code>tech.truverion.id.rec.ios</code></td></tr></tbody></table>

Build with Xcode on a Mac. Place the SDK frameworks beside the Xcode project, add a license for the app's bundle ID, and select your signing team. Run on a physical iPhone to test the camera and native SDK together.

## Verify your integration

1. **Build on the target platform.** Follow the linked sample guide and record the SDK build, OS, and device or host architecture.
2. **Verify activation.** Check the demo’s SDK status. Compare the license with the engine build and, on mobile, the exact application or bundle ID.
3. **Check the expected output.** Run a known-good input and confirm the result described in the sample guide. Keep the build and SDK versions with your test notes.

For the complete project list and package access, see [Demos & Downloads](../resources-and-support/demos-and-downloads.md).
