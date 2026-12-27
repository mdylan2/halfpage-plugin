---
name: halfpage
description: Segments cells and nuclei in fluorescence and brightfield microscopy images on the HalfPage platform (managed GPUs, no local install), through its REST API or hosted MCP connector. Upload TIFF/OME-TIFF images, single- or multi-channel, segment many images and channels in one call with a generalist or a lab-trained model, poll the jobs, then export per-object measurements (CSV), ROIs (GeoJSON, ImageJ/Fiji ROI zip) or an outline overlay. Use when the user mentions HalfPage or halfpagetechnologies.com, wants cell or nucleus segmentation, cell counting, confluency, object outlines or per-cell measurements from microscopy images without running models locally, or holds an hp_live_ API key.
license: MIT
compatibility: Requires a HalfPage account and network access. The REST recipes use Python 3.10+ with `requests` and an API key in HALFPAGE_API_KEY (Settings > API Keys in the app). Agent hosts with MCP support can use the hosted connector at https://api.halfpagetechnologies.com/backend/mcp (OAuth sign-in, no key).
metadata:
  version: "1.0"
  last-reviewed: "2026-12-21"
  skill-author: HalfPage Technologies
  trigger-keywords: cell segmentation, nucleus segmentation, nuclei, cell counting, confluency, microscopy image analysis, fluorescence microscopy, brightfield, multiplex, TIFF, OME-TIFF, ROI export, ImageJ ROI, Fiji, GeoJSON, per-cell measurements, HalfPage
  openclaw:
    primaryEnv: HALFPAGE_API_KEY
    envVars:
    - name: HALFPAGE_API_KEY
      required: true
      description: HalfPage API key (hp_live_...) sent as a bearer token.
---

# HalfPage

HalfPage runs cell and nucleus segmentation on managed GPUs. A researcher uploads
microscopy images, segments them in bulk, reviews and corrects the outlines in the
web viewer, and exports measurements and ROIs. Use it when the user wants
segmentation results without installing models or a GPU. For a fully local
pipeline, use a local tool such as CellProfiler instead.

## Sources and review scope

- API reference and OpenAPI document: https://docs.halfpagetechnologies.com
  (`/api-reference/openapi.json`; live spec at
  `https://api.halfpagetechnologies.com/backend/openapi.json`).
- Docs index for agents: https://docs.halfpagetechnologies.com/llms.txt
- Connector guide: https://docs.halfpagetechnologies.com/connect-ai-apps

Fetch the live OpenAPI document before composing a request. Where this skill and
the spec differ, follow the spec.

## Access

Pick one:

1. **MCP connector (agent hosts).** Add `https://api.halfpagetechnologies.com/backend/mcp`
   as a remote MCP server. The user signs in to HalfPage in the browser and
   approves. Tools: `list_images`, `list_models`, `list_templates`,
   `upload_images`, `finish_uploads`, `run_pipeline`, `get_results`,
   `get_measurements`, `train_model`, `share_image`, `list_shares`,
   `revoke_share`. The tools act as the user and see only what the user's lab
   can see.
2. **REST API (scripts).** Base URL `https://api.halfpagetechnologies.com/backend/api/v1`.
   Send `Authorization: Bearer $HALFPAGE_API_KEY`. Keep the key out of files,
   logs and chat transcripts.

Every image counts against the plan's storage cap, and each image's first
analysis counts against its analysis allowance. A call over a limit returns HTTP
402 (REST) or an error naming the limit (MCP): tell the user which limit it is
rather than retrying.

## Workflow (REST)

```python
import os, time, requests

BASE = "https://api.halfpagetechnologies.com/backend/api/v1"
s = requests.Session()
s.headers["Authorization"] = f"Bearer {os.environ['HALFPAGE_API_KEY']}"

# 1. Upload: one call creates the image, converts it and returns it ready.
with open("image.tif", "rb") as f:
    r = s.post(f"{BASE}/upload", files={"file": f})
r.raise_for_status()
image_id = r.json()["image"]["id"]

# 2. Pick a model: shared base models (e.g. "Generalist") plus the lab's own.
models = s.get(f"{BASE}/models").json()
model_id = next(m["id"] for m in models if m["name"] == "Generalist")

# 3. Segment: one row per image and channel (0-based; 0 for single-channel).
rows = [{"image_id": image_id, "channel": 0, "model_id": model_id}]
run = s.post(f"{BASE}/pipeline/run", json={"segment": rows})
run.raise_for_status()
result = run.json()[0]
if result["error"]:
    raise RuntimeError(result["error"])

# 4. Poll each job until it finishes.
for job_id in result["job_ids"]:
    while True:
        job = s.get(f"{BASE}/pipeline/jobs/{job_id}").json()
        if job["status"] == "SUCCEEDED":
            print("[OK]", job_id, job.get("cell_count"), "objects")
            break
        if job["status"] in ("FAILED", "CANCELLED"):
            raise RuntimeError(f"[FAIL] {job_id} {job['status']}")
        time.sleep(5)

# 5. Export. Add ?channel=N for a channel of a multi-channel image.
for name in ("measurements.csv", "rois.geojson", "rois.zip", "overlay.png"):
    out = s.get(f"{BASE}/export/{image_id}/{name}")
    out.raise_for_status()
    open(name, "wb").write(out.content)
```

Status moves `ENQUEUED` -> `PICKED_UP` -> `PROCESSING` -> `SUCCEEDED`
(or `FAILED` / `CANCELLED`). Segment many images at once by sending many rows in
one `POST /pipeline/run` (up to 10,000 rows); each image comes back with its own
`job_ids` or `error`, so one bad image does not stop the rest.

### Large files

For files over a few hundred MB, send JSON `{"name": ..., "size": <exact bytes>}`
to the same `POST /upload`. It returns presigned part URLs: `PUT` each
`part_size` chunk to its URL **without** the Authorization header, then
`POST /upload/{image_id}/complete` and poll `GET /upload/{image_id}` until
`upload_status` is `ready`. `DELETE /upload/{image_id}` abandons an upload and
frees its storage.

### Cell size

Each segment row takes optional `settings.cell_size`, the typical object diameter
in pixels. Leave it out to segment the image as it is. Set it when objects are
much larger or smaller than typical cells at the image's magnification, and
check the result before running a whole batch.

## Workflow (MCP)

1. `list_images` to find images; only `ready` images can be run.
2. `list_models` (and `list_templates` for the lab's saved analyses), then
   `run_pipeline`: `segment` rows, one per image and channel, and `analyze`
   rows for colocalization or Process steps.
3. `get_results` with the returned job ids until each is `SUCCEEDED`, then
   `get_measurements` for the per-cell numbers.
4. Link the user to `https://halfpagetechnologies.com/<image_id>` to review and
   refine outlines in the viewer.

To upload through MCP, call `upload_images`, `PUT` each whole file to the `url` it
returns, then call `finish_uploads`. This needs a host that can send files (for
example a coding agent with a shell). Otherwise send the user to the
dashboard to drop files in, then continue from step 1.

## Scientific caveats

- Segmentation is a model prediction. Inspect outlines on a few representative
  images, in every condition, before trusting counts or measurements for a
  whole experiment. Corrected outlines can be used to train a lab model in the
  app.
- Use the same model and settings across conditions you compare.
- Segmenting a channel again replaces the outlines a model drew. Outlines the user
  drew or fixed in the viewer are kept. Ask before re-segmenting a channel the
  user has already reviewed.
- A Process with `replace` deletes the original images once the new ones are ready,
  and a share link lets anyone who has it view the image without signing in. Do
  either only when the user asks.
- `overlay.png` is a presentation image on a normalized preview; it does not
  keep the original bit depth or metadata. Measure from `measurements.csv` or
  the ROIs, not from the overlay.
- Pixel measurements are in pixels unless the image carries a physical pixel
  size; check the CSV's units before reporting areas.
- Multi-channel images are segmented per channel. Say which channel holds the
  nuclei or cytoplasm marker rather than guessing.
