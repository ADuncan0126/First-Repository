---
icon: key
---

# Licensing & Activation

Activate **Truverion ID Document Liveness Detection** on the Linux host that will run the demo. Complete [Installation](installation.md) first.

## Request a license

Contact [Truverion Support](../../../../resources-and-support/contact-and-support.md) with the project name, native SDK version, Ubuntu version, CPU architecture, and intended use. If the license issuer asks for a hardware ID, obtain it on the target host using the instructions for your SDK release.

## Configure activation

Use the activation method issued for your build. Run the demo from the folder containing `run_all.sh`.

{% tabs %}
{% tab title="Online key" %}

Set `LICENSE_KEY` in the same terminal that will launch the demo. Replace the placeholder locally.

```bash
export LICENSE_KEY="<issued-license-key>"
```

{% endtab %}
{% tab title="Offline file" %}

Place the issued `license.txt` beside `run_all.sh`. Confirm the account running the demo can read it.

{% endtab %}
{% endtabs %}

Keep the key or license file private. Share a redacted error code or message if you need help.

## Verify activation

1. Start Streamlit with `./run_all.sh -s` or FastAPI with `./run_all.sh -f`. Keep the Python environment from the installation step active.
2. Check the status shown in Streamlit or request `GET /health` on the FastAPI service. Use the address and port shown by the launcher.
3. Run an approved input from the [Sample Application](sample-application.md). Confirm the SDK returns the expected result for that input. The health response alone does not prove that inference succeeds.

## If activation fails

| Symptom | What to check |
| --- | --- |
| Key or file is missing | Check the environment variable in the shell used to launch the demo, or confirm `license.txt` is in the demo root and readable. |
| License is rejected | Check the license type, SDK build, and target host. Verify the hardware ID if the license is bound to one. |
| Native engine fails to initialize | Check the files under `engine/model/` and the matching native dependencies in the installation guide. |

See [Troubleshooting](../../../../resources-and-support/troubleshooting.md) for additional recovery steps.
