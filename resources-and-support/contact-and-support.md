---
description: "Request a demo or license, get help choosing an SDK, or send the technical details needed to investigate an issue."
icon: comments
---

# Truverion SDK Support

Contact Truverion for help choosing an SDK, obtaining a demo package or license, or resolving an integration issue.

| Channel | Contact |
| --- | --- |
| <i class="fa-envelope">envelope</i> Email | [contact@truverion.tech](mailto:contact@truverion.tech) |
| <i class="fa-telegram">telegram</i> Telegram | [@truverion](https://t.me/truverion) |
| <i class="fa-whatsapp">whatsapp</i> WhatsApp | [+1 (706) 254-1372](https://wa.me/17062541372) |

## Request a demo or license

For a project ZIP, follow [Request demo access](demos-and-downloads.md#request-demo-access) and include your Google account email. For a native SDK package or license, include the project name, edition if applicable, and the details below.

| Platform | Include in your request |
| --- | --- |
| Linux | Ubuntu version and CPU architecture. For an offline license, include the hardware ID printed by `./run_all.sh --hwid` on the target host or VM. Save the issued `license.txt` beside `run_all.sh`. |
| Android | The exact `applicationId` in the app module’s Gradle file. |
| iOS | The exact bundle identifier of the app target in Xcode. |

See [License Options](license-options.md) for the default identifiers and links to each activation guide.

## Report a technical issue

Check [Troubleshooting](troubleshooting.md) first. If the issue persists, include:

1. **Project and environment.** Demo name, edition, SDK or demo version, OS version, and device model or host architecture.
2. **First step that fails.** Say whether it happens during build, installation, activation, camera capture, or an API request.
3. **Steps and result.** Include the steps to reproduce the issue, the expected result, and what happened instead.
4. **Error details.** Copy the exact error message or code and include a short, redacted log excerpt if available. For an API issue, include the endpoint and HTTP status.

Before sending diagnostics, remove license keys, credentials, biometric templates, face images, identity documents, and personal data.

## Find the right SDK

Start with [Choose an SDK](../get-started/choose-an-sdk.md) for the capabilities you need. Check [Platform Compatibility](../get-started/platform-compatibility.md) for sample requirements on Linux, Android, and iOS.
