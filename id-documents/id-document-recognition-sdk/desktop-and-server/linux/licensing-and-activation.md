---
description: "Get the Linux host ID, install the offline license for ID Recognition, and check that the engine starts."
icon: key
---

# ID Recognition License Activation on Linux

Activate **Truverion ID Document Recognition** on the Linux host that will run the demo. Complete [Installation](installation.md) first.

## Request a license

Contact [Truverion Support](../../../../resources-and-support/contact-and-support.md) with the project name, native SDK version, Ubuntu version, CPU architecture, and intended use.

On the host or VM that will run the SDK, print its hardware ID from the demo directory before requesting an offline license:

```bash
./run_all.sh --hwid
```

`./run_all.sh -h` prints the same ID. Include the output in your license request. The command reads the hardware ID before activation. A successful HWID lookup confirms that the SDK can report the host ID.

## Install the offline license

Truverion issues offline licenses for Linux. Save the issued `license.txt` in the demo root, beside `run_all.sh`, and confirm that the account running the demo can read it.

Keep `license.txt` private. Share a redacted error code or message if you need help.

## Verify activation and engine initialization

The SDK starts in two stages. Activation return code `0` means the license was accepted. Engine initialization must then succeed before the demo can process an image.

Run `./run_all.sh --check-sdk` to check native loading, activation, and initialization before starting the service.

1. Start Streamlit with `./run_all.sh -s` or FastAPI with `./run_all.sh -f`.
2. ID Document Recognition `/health` reports the current state without initializing the engine.
3. Run an approved input from the [Sample Application](sample-application.md). Confirm the SDK returns the expected result for that input. The health response alone does not prove that inference succeeds.

## Troubleshoot licensing and startup

| Symptom | What to check |
| --- | --- |
| License file is missing | Confirm `license.txt` is beside `run_all.sh` and readable by the account running the demo. |
| License is rejected | Check the license type, SDK build, and target host. Verify the hardware ID if the license is bound to one. |
| Activation returns `0`, then initialization fails or the process exits | Check the files under `engine/data/` and the matching native dependencies in the installation guide. |

See [Troubleshooting](../../../../resources-and-support/troubleshooting.md) for additional recovery steps.
