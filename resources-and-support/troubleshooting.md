---
icon: wrench
description: Diagnose installation, activation, camera, and API issues in Truverion demos.
---

# Troubleshooting

Find the first step that fails. Check that the project builds or the service starts, then confirm SDK activation and try one known-good input. Use [Platform Compatibility](../get-started/platform-compatibility.md) to check the expected toolchain and device requirements.

## Linux

| Symptom | What to check |
| --- | --- |
| Engine or model missing | Check the sample guide for the expected paths. Supply the matching authorized engine, models, and dependencies, then restart. |
| Native library cannot be loaded | Check the host architecture and the SDK’s required native library versions. Use compatible OpenSSL libraries supplied or documented for the build. |
| Python environment was copied from another host | Move the old `.venv` aside and rerun `./install.sh` on the target Ubuntu machine. |
| ID recognition fails to start the OCR helper | Confirm the runtime user can access `/tmp` and the matching OCR native libraries are present. Run `./run_all.sh --check-sdk` from the demo root. |
| Activation fails | Check the demo’s [license variable](license-options.md) in the terminal that launches it, or the project-root `license.txt` for offline activation. Use `./run_all.sh --hwid` on the target Linux machine to check the hardware ID. |
| Port already in use | Use the port configuration in the demo guide or stop the conflicting process if you manage it. |
| HTTP `413` | Reduce the image or total upload size to the limits in the demo’s API reference. |
| HTTP `422` | Read the response detail and check the endpoint, content type, required field names, and input format. |
| HTTP `503` | Check SDK initialization and activation. For 1:N Face Identification, also check PostgreSQL connectivity, pgvector, and schema setup. |
| Streamlit camera is unavailable | Check the browser and operating system camera permissions. Try the image upload path if you have a local test image. |

Use `/health` to check the readiness information exposed by the service, then send a sample request to confirm the SDK processes an image. For ID Document Liveness, allow for a cold start. If the worker fails, retry once with a known-good test image and record any repeated error.

## Android

| Symptom | What to check |
| --- | --- |
| Gradle sync fails | Open the project root containing `settings.gradle`, select JDK 17 for Gradle, and install the SDK platform listed for the sample. Use the included Gradle wrapper. |
| Build reports a missing AAR | For ID Scan, place the licensed AAR at `libidsdk/idsdk.aar`. For Face Core or Pro, keep the included `facesdk.aar` with its matching edition. |
| App installs but the SDK is unavailable | Check that the license is at `app/src/main/assets/license` with no extension and matches the app module’s exact application ID. Rebuild after replacing the asset. |
| Camera does not open | Test on a supported physical ARM device. Check the app’s camera permission in Android settings and reopen the app. |

See [Demos & Downloads](demos-and-downloads.md#android-demos) for the installation and activation guide for each Android project.

## iOS

| Symptom | What to check |
| --- | --- |
| Xcode cannot find or load a framework | Place the compatible framework files beside the project, as shown in its installation guide. Check the app target’s framework links and embedding settings. |
| Xcode cannot sign or install the sample | Select your development team in **Signing & Capabilities** and choose a connected physical iPhone. Check that the bundle identifier matches the one you intend to license. |
| App opens but the SDK is unavailable | Check that the issued `license.txt` is included in the app bundle and matches the app target’s bundle identifier. Rebuild and check the SDK status again. |
| Camera or photo is unavailable | Check camera permission in iOS Settings. If the selected photo is stored in iCloud Photos, open it in Photos first so it can download. |

See [Demos & Downloads](demos-and-downloads.md#ios-demos) for the installation and activation guide for each iOS project.

## When the SDK is ready but the result is wrong

- **Face recognition.** Check that the reference profile is enrolled and that one unobstructed face is visible. In the combined mode, check for a liveness result before diagnosing the match.
- **ID document recognition.** Try a sharp, upright photo with all document edges visible and minimal glare. Confirm that your SDK release supports the document type and the fields you expect.

If the issue persists, include the project and SDK versions, device or host, first failing step, and exact error in your [support request](contact-and-support.md). Redact license keys, face images, and identity document data.
