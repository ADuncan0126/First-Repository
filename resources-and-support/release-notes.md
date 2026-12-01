---
icon: clipboard-list
---

# Release Notes

## Linux demo API versions

| Demo | FastAPI version | Default port |
| --- | --- | --- |
| Face Recognition | `1.0.0` | `8000` |
| Face Liveness Detection | `1.0.0` | `8000` |
| ID Document Recognition | `1.0.0` | `8000` |
| ID Document Liveness Detection | `1.0.0` | `9000` |
| Face Identification (1:N) | `3.0.0` | `8000` |

## Face Identification 3.0.0

- Adds persistent enrollment and saved-gallery search using PostgreSQL and pgvector.
- Adds API operations to enroll, list, and delete gallery entries.
- Supports a one-off search with photos uploaded alongside the probe.

To populate the new gallery from an earlier SQLite or Qdrant demo, re-enroll the original reference photos. See [Implement 1:N Face Identification](../build-a-workflow/implement-1-n-face-identification.md) for setup and request examples.

The versions above identify the demo API. Check the SDK package for the native engine version and the app project for mobile build versions.
