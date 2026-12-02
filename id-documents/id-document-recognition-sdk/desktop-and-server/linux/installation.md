---
icon: box
---

# Installation

Set up **Truverion ID Document Recognition** on Ubuntu 22.04 LTS.

## Before you begin

<a href="https://drive.google.com/file/d/1a649A0x754oN7SQ3qESYLJCkRbT4EmlA/view?usp=sharing" class="button primary" data-icon="download">Truverion-ID-Document-Recognition-Demo.zip</a>

- Extract the ZIP.
- Obtain the native SDK package for this demo from [Contact & Support](../../../../resources-and-support/contact-and-support.md) if you do not already have it.
- Use a host with network access for the package downloads and an account with `sudo` access. The installer installs Ubuntu packages and copies native libraries into `/usr/lib`.

## Add the SDK files

Open the extracted demo folder containing `install.sh`. Copy the contents of the supplied SDK package so its `engine/` and `dependency/` directories sit beside that script. Preserve the original subfolders and any symbolic links.

| Path from the demo root | Purpose |
| --- | --- |
| `engine/header.py` and `engine/bin/` | Python SDK entry point and engine data |
| `dependency/libimutils.so_for_ubuntu22` | Native helper for the Ubuntu version |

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
