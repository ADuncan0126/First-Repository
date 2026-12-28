---
description: "Enroll reference portraits, search a gallery with a probe image, and interpret candidate scores in the Linux demo."
icon: users
---

# Implement 1:N Face Identification

Enroll reference photos once, then search the saved gallery with a **probe photo**. The Linux demo extracts a face embedding for each enrolled photo and stores it in PostgreSQL with pgvector. Streamlit and FastAPI use the same gallery. For a claimed identity with one reference portrait, use [1:1 selfie-to-ID comparison](match-a-selfie-to-an-id-portrait.md).

![Enrollment stores reference embeddings in PostgreSQL. A probe embedding searches the saved gallery and returns ranked candidates.](../.gitbook/assets/face-identification-workflow.svg)

## <i class="fa-box">:box:</i> Set up the Linux demo

Use **Ubuntu 22.04 x86-64**. Extract `Truverion-Face-Identification-Demo.zip`, then open a terminal in the extracted directory.

[Request demo access](../resources-and-support/demos-and-downloads.md#request-demo-access) if you haven’t been approved. After approval, sign in to Google Drive with the account you used for the request.

<a href="https://drive.google.com/file/d/1Lx8XPdmR2ZE8A4GQzOGQ11_yU3cQlr_H/view?usp=sharing" class="button primary" data-icon="download">Download after approval · Truverion-Face-Identification-Demo.zip</a>

1. Copy the updated Face Recognition SDK’s `engine/` and `dependency/` folders into the extracted project. To reuse an SDK folder elsewhere, export `TRUVERION_SDK_ROOT` as the absolute path to the directory containing both folders before installation and launch. The gallery adapter uses `engine/header.py` and reads each 2048-byte face template as 512 little-endian float32 values.
2. Run `chmod +x install.sh run_all.sh`, then `./install.sh` as your normal user with `sudo` available. The installer creates `.venv` on this host.
3. Run `./run_all.sh --hwid` on the target host and send the hardware ID to Truverion. Save the issued `license.txt` in the demo root beside `run_all.sh`.
4. Run `./run_all.sh --check-sdk` to verify SDK activation and initialization before starting the apps.

### Configure PostgreSQL and pgvector

Use matching server and extension versions. For PostgreSQL 16 on Ubuntu, enable the [official PostgreSQL APT repository](https://www.postgresql.org/download/linux/ubuntu/) if needed, then run:

```bash
sudo apt update
sudo apt install postgresql-16 postgresql-16-pgvector
sudo systemctl enable --now postgresql
```

For a fresh local setup, run these commands from the extracted project directory as your regular Linux user. Skip role or database creation if it already exists and verify that the role owns the database or has the necessary privileges.

```bash
sudo -u postgres createuser "$(id -un)"
sudo -u postgres createdb --owner="$(id -un)" truverion
sudo -u postgres psql --dbname=truverion --set=ON_ERROR_STOP=1 -c 'CREATE EXTENSION IF NOT EXISTS vector;'
psql --dbname=truverion --set=ON_ERROR_STOP=1 --file=database/schema.sql
```

Both services default to the local `truverion` database as the current Linux user. Set `TRUVERION_DATABASE_URL` before launch if you use another database, role, or port. If you have multiple PostgreSQL clusters, use the same cluster for schema setup and application launch.

### Launch and verify

* Run `./run_all.sh` for both services, `./run_all.sh -s` for Streamlit only, or `./run_all.sh -f` for FastAPI only.
* Open Streamlit at `http://127.0.0.1:8501` or the API docs at `http://127.0.0.1:8000/docs`.
* Use `./run_all.sh --check-sdk` to confirm both license activation and engine initialization. Use `http://127.0.0.1:8000/health` to inspect the running API’s SDK status. Check database connectivity separately with `GET /api/gallery`. An empty gallery on a fresh install is expected.

## <i class="fa-images">:images:</i> Enroll and search

1. In Streamlit, select reference photos with one clear face per photo and click **Enroll photos**. The database stores the embedding, filename, preview, and a stable photo ID.
2. Confirm the enrolled photos appear in the gallery. Use **Manage enrolled photos** to remove an entry.
3. Upload a probe photo and run the search. Review the enrolled filename, similarity score, and threshold decision in the ranked results. Try a photo of someone whose reference is enrolled, then try a photo of someone absent from the gallery.
4. If you used an earlier SQLite or Qdrant gallery, re-enroll the original photos to populate PostgreSQL.

Enroll up to **50 photos per batch**, with a combined limit of **49 MiB**. Each photo can be up to **15 MiB and 20 megapixels**. These upload limits apply to a batch, while the saved gallery can contain photos from multiple batches.

## <i class="fa-code">:code:</i> Use the FastAPI endpoints

| Endpoint                         | Purpose                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------- |
| `POST /api/gallery`              | Enroll photos using repeated multipart `gallery` fields. Returns the new photo UUIDs. |
| `GET /api/gallery`               | List enrolled photos. Pass the returned `next_cursor` as `cursor` for the next page.  |
| `DELETE /api/gallery/{photo_id}` | Remove an enrolled photo by UUID.                                                     |
| `POST /api/search`               | Search the saved gallery with one multipart `probe` file.                             |

```bash
curl http://127.0.0.1:8000/api/gallery \
  -F 'gallery=@portrait-a.jpg' \
  -F 'gallery=@portrait-b.jpg'

curl http://127.0.0.1:8000/api/search \
  -F 'probe=@probe.jpg' \
  -F 'threshold=0.67' \
  -F 'top_k=5'
```

### Verify the gallery and search

1. Check that enrollment returns an `ids` list. Call `GET /api/gallery` and confirm that the returned photos include the enrolled filename.
2. Search with a different approved photo of the same enrolled person. Confirm that the expected candidate appears and check `meets_threshold`.
3. Search with a photo of someone absent from the gallery. Check the outcome even if the response includes ranked candidates.

```bash
curl -sS http://127.0.0.1:8000/health
curl -sS http://127.0.0.1:8000/api/gallery
```

For example, a saved-gallery search can return the following shape. The score and timing are illustrative.

```json
{
  "status": "match",
  "threshold": 0.67,
  "gallery_size": 2,
  "match_count": 1,
  "candidates": [
    {
      "gallery_id": "11111111-1111-4111-8111-111111111111",
      "label": "portrait-a.jpg",
      "similarity": 0.81,
      "meets_threshold": true
    }
  ],
  "processing_time_ms": 42.8
}
```

The saved search defaults to a threshold of `0.67` and returns up to five candidates. Set `top_k` from 1 to 50. Each candidate includes `gallery_id`, `label`, `similarity`, and `meets_threshold`. `gallery_size` counts all enrolled photos, and `match_count` counts qualifying candidates in the returned list.

For a one-off search, send repeated `gallery` fields with the probe to `POST /api/search`. This uses pairwise SDK scoring and has a **64 MiB** combined upload limit. Calibrate the two search modes separately because their scores come from different methods.

## <i class="fa-sliders">:sliders:</i> Interpret results and calibrate

Saved-gallery search ranks embeddings by exact cosine similarity and normalizes the score with `(cosine + 1) / 2`. A candidate passes when its score is **strictly greater than** the threshold.

| Outcome             | What to check                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `match`             | At least one returned candidate exceeds the threshold. Review the ranked candidates before making an identity decision.   |
| `no_match`          | No returned candidate exceeds the threshold. Below-threshold candidates can still appear.                                 |
| HTTP `409`          | The saved gallery is empty. Enroll reference photos first.                                                                |
| HTTP `413` or `422` | Check upload limits, image quality, and request fields.                                                                   |
| HTTP `503`          | Check SDK status and database connectivity separately. Verify the license, database role, pgvector extension, and schema. |

Calibrate with enrolled and unenrolled probes under representative capture conditions and gallery sizes. Measure false positive and false negative identification rates at the selected threshold and rank. See [NIST FRTE 1:N Identification](https://pages.nist.gov/frvt/html/frvt1N.html).

Restrict gallery access, define retention and deletion for embeddings and previews, and keep biometric data and credentials out of routine logs.
