---
description: "Prepare Ubuntu, install dependencies, and check the native files for the Truverion ID Recognition demo."
icon: box
---

# Install the ID Recognition SDK on Linux

Set up **Truverion ID Document Recognition** on Ubuntu 22.04 LTS.

## Before you begin

[Request demo access](../../../../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1zXim4300pG8r8TuJmMwOTWv8Az7Sm9o7/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-ID-Document-Recognition-Demo.zip</a>

- Extract the ZIP into a fresh folder on the target Ubuntu host. If you copied an existing `.venv` from a different machine, move it aside before installing.
- Obtain the native SDK package for this demo from [Contact & Support](../../../../resources-and-support/contact-and-support.md) if you do not already have it.
- Use a host with network access for the package downloads and an account with `sudo` access. The installer installs Ubuntu packages and copies native libraries into `/usr/lib`.

## Add the SDK files

Open the extracted demo folder containing `install.sh`. Copy the contents of the supplied SDK package so its `engine/` and `dependency/` directories sit beside that script. Preserve the original subfolders and any symbolic links.

| Path from the demo root | Purpose |
| --- | --- |
| `engine/header.py`, `engine/libidsdk.so`, and `engine/data/` | Updated OCR entry point, native library, and model files |
| `dependency/libimutils.so_for_ubuntu22` | Native helper for the Ubuntu version |

Keep vendor dependency subdirectories and symbolic links intact. The updated engine reads models from `engine/data/`. Older engine layouts may use `engine/bin/`. The runtime account needs access to `/tmp` for the OCR helper.

## Install and verify dependencies

Run the installer from the demo root. It creates a local `.venv` and installs the Python requirements there.

```bash
chmod +x install.sh run_all.sh
./install.sh
.venv/bin/python -m pip check
```

The Python check should report `No broken requirements found.` It checks Python dependencies. The first sample run verifies native loading and initialization.

If the installer reports a missing path, compare the extracted files with the table above. If the engine reports a missing `libttvcore.so` or `libcrypto.so.1.1`, use the matching native SDK package and its documented dependencies. See [Troubleshooting](../../../../resources-and-support/troubleshooting.md) for library-loading errors.

## Continue to activation

Complete [Licensing & Activation](licensing-and-activation.md), then run the [Sample Application](sample-application.md) with an approved test image.
