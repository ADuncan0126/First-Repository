---
icon: wrench
---

# Troubleshooting

| Symptom                 | Recovery                                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| Engine or model missing | Supply the matching authorized assets and restart.                                            |
| Loader failure          | Check matching architecture and vendor-compatible libraries. Do not symlink OpenSSL versions. |
| License failure         | Check the required variable or root `license.txt`.                                            |
| Port in use             | Stop the conflicting process or use a separate supported configuration.                       |
| HTTP `413` | Reduce the file or request size to the limits in the demo’s API reference. |
| HTTP `422` | Check required field names, content type, and input format. Read the response detail to identify the invalid field. |
| HTTP `503` | Check SDK initialization, native libraries, and license status. For Face Identification, also check whether the gallery database is reachable. |
| Camera unavailable      | Grant browser or desktop camera permission, then retry.                                       |

`/health` reports configuration, not successful inference. For ID Document Liveness, allow cold start and retry a failed worker once with an approved fixture.

If the issue persists, see [Contact & Support](contact-and-support.md) for what to include in a report.

## <i class="fa-list-check">:list-check:</i> Identify where the failure starts

Check installation, activation, and inference in that order. Run a known-good test input after the app or service reports ready. Include the first failing step and error code in your support request.
