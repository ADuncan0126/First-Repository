---
description: "Identify your SDK build and review setup changes before upgrading a Linux, Android, or iOS sample."
icon: clipboard-list
---

# Truverion SDK Release Notes

Use this page to identify the version you’re running and check whether an upgrade changes your setup. The Linux API, native SDK engine, and mobile app each have their own version.

## Linux

| Demo | Demo API version | Default API port | Reference |
| --- | --- | --- | --- |
| Truverion Face Recognition | `1.0.0` | `8000` | [API Reference](../face-biometrics/face-recognition-sdk/desktop-and-server/linux/api-reference.md) |
| Truverion Face Liveness Detection | `1.0.0` | `8000` | [API Reference](../face-biometrics/face-liveness-detection-sdk/desktop-and-server/linux/api-reference.md) |
| Truverion ID Document Recognition | `1.0.0` | `8000` | [API Reference](../id-documents/id-document-recognition-sdk/desktop-and-server/linux/api-reference.md) |
| Truverion ID Document Liveness Detection | `1.0.0` | `9000` | [API Reference](../id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/api-reference.md) |
| Truverion Face Identification (1:N) | `3.0.0` | `8000` | [Gallery setup and API examples](../build-a-workflow/implement-1-n-face-identification.md) |

To verify your Linux demo API version, open `/docs` on the running service. Use the port printed by the launcher if it differs from the default. Check the native SDK package or the demo’s readiness output for the engine version when available.

### Linux demo upgrade

Extract the current demo ZIP into a fresh folder on the target Ubuntu host. Add the matching `engine/` and `dependency/` directories and run `./install.sh` there to build a local `.venv`. Use `./run_all.sh --hwid` on that host when requesting an offline license. Place the issued `license.txt` beside `run_all.sh`.

| Demo | Upgrade notes |
| --- | --- |
| Face Recognition | Preserve the bundled OpenVINO layout and use the native helper for your Ubuntu version. Run `./run_all.sh --check-sdk` before launching. |
| Face Liveness Detection | Use the matching v7 SDK. The sample uses `0.70` as its default liveness threshold. Verify with a sample inference. |
| ID Document Recognition | Keep the updated OCR models in `engine/data/` and the matching libraries alongside the engine. Run `./run_all.sh --check-sdk` before launching. |
| ID Document Liveness Detection | Keep the models in `engine/model/`. The installer creates `.venv`. Verify with a sample inference. |
| Face Identification (1:N) | Use the updated Face Recognition engine and dependencies. Configure PostgreSQL and pgvector for the saved gallery, then run `./run_all.sh --check-sdk` and test a gallery search. |

Start from [Demos & Downloads](demos-and-downloads.md) for access and the project’s installation guide.

### Face Identification 3.0.0

- Stores enrolled embeddings in PostgreSQL with pgvector. Streamlit and FastAPI use the same gallery.
- Adds API operations to enroll, list, and delete gallery entries.
- Supports one-off searches with reference photos uploaded alongside the probe.

For an upgrade from an earlier SQLite or Qdrant demo, set up PostgreSQL and re-enroll the original reference photos. Follow the [Face Identification workflow](../build-a-workflow/implement-1-n-face-identification.md) to verify enrollment and run a search against the saved gallery.

## Android

Find the installed project’s `versionName` and `versionCode` in the app module’s Gradle configuration. Record the application ID and the native SDK build when comparing builds or requesting support. See [Android demos](demos-and-downloads.md#android-demos) for the project and setup guides.

## iOS

Find the **Version** and **Build** values for the app target in Xcode. Record the bundle identifier and the installed native framework release when comparing builds or requesting support. See [iOS demos](demos-and-downloads.md#ios-demos) for the project and setup guides.
