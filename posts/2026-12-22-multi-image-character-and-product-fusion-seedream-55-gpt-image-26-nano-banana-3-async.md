Generating a pretty standalone image from text is solved. Generating **production keyframes where the exact same protagonist, exact same product geometry, and exact same lighting setup survive across 20 shots or 6 e-commerce detail banners** is still where most automated pipelines fall apart.

In real multi-image fusion workflows — short-drama storyboard keyframes, SKU campaign suites, and virtual lookbooks — engineers repeatedly hit four sharp operational traps:

1. **Routing reference edits to the wrong endpoint**: Sending reference images to `/v1/images/generations` instead of `/v1/images/edits`, or writing local disk paths inside a JSON payload that a remote API server can never read.
2. **Silent pixel drift on rigid storefront slots**: Requesting `1536x1024` or `1200x1200` for an ad banner and receiving an approximate aspect ratio that breaks downstream layout templates.
3. **Dirty background cutouts**: Generating a flat RGB image and running a post-hoc segmentation model that chews up glass reflections, hair strands, or translucent shadows instead of emitting true RGBA transparency directly.
4. **Sync timeouts and double-billing on heavy 5–9 reference jobs**: Letting a default 60-second HTTP timeout abort a high-resolution multi-plate render — then having retry middleware fire a second paid `POST` while the first job is still finishing.

In this guide, we build a complete **Python 3.12 + httpx multi-image fusion pipeline** across **Seedream 5.5 (up to 9 refs)**, **Seedream 5.0 Pro (5 refs with failover)**, **GPT-Image-2.6 / `gpt-image-2.6-exact` / GPT-Image-2.5**, **Nano Banana 3 (native 8K + true RGBA + 14 aspect ratios)**, and **Midjourney v8.2 (5 refs, flat per-request)** — backed by **receipt-safe async image polling (`/v1/images/edits/async`)** and **12-hour signed URLs** behind one API key.

![3 Production Multi-Image Fusion Tracks and 4-Step Async Persistence Pipeline](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-22/body_01_workflow_en.png)

---

## 1. Live Multi-Image Model Matrix (Verified `2026-12-22`)

Every model ID and capability below is verified live against the zero-auth catalog at `GET https://lxmone.xyz/api/v1/docs/model-catalog` (`purpose == "image"`, `available == true`, 24 active image models total):

| Live Model ID | Reference Capacity | Output Tiers & Aspect Ratios | Key Production Capability | Best Workload |
|---|---|---|---|---|
| **`seedream-5.5`** | Up to **9 reference images** | **1080p (1K)** & **2K** across 6 ratios (`1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `21:9`) | High multi-plate consistency; sync & async compatible | Short-drama master keyframes (cast + wardrobe + props + set) |
| **`seedream-5.0-pro`** | Up to **5 reference images** | **1080p** across 6 ratios (`1:1` to `21:9`) | Automatic primary/backup failover; async recommended for heavy edits | Batch studio renders needing automatic upstream failover |
| **`gpt-image-2.6`** / **`gpt-image-2.6-exact`** / **`gpt-image-2.5`** | Multi-image editing | **1K / 2K / 4K** with automatic aspect-ratio normalization | Exact pixel dimension enforcement (Lanczos scale + center crop, zero pixel drift) & high concurrency | E-commerce hero banners, ad creatives, exact-size UI assets |
| **`nano-banana-3`** | Multi-image editing | Native **1K / 2K / 4K / 8K** across **14 aspect ratios** (incl. `1:4`, `4:1`, `1:8`, `8:1`) | **True RGBA transparency** & lossless upscaling | Transparent SKU cutouts, ultra-wide web headers, print-grade 8K |
| **`Midjourney-v8.2`** | Up to **5 reference images** | **1080p** across 6 ratios (`1:1` to `21:9`) | Flat per-request billing on success; works on `/generations`, `/edits`, and `/async` | Editorial moodboards, art-directed hero frames, stylized posters |
| **`grok-imagine-image-2.0`** | Text-to-image & image-to-image | **1K** | Fast, lightweight single-pass generation & edits | Rapid storyboard exploration and low-latency drafts |

Instead of maintaining five vendor accounts and five mismatched SDKs, all 24 active image models share the same OpenAI-compatible base URL (`https://lxmone.xyz/v1`) and bearer authentication — and you can query live availability before routing so retired IDs never break your pipeline.

---

## 2. Trap #1: `/v1/images/generations` vs `/v1/images/edits` (JSON URLs vs Multipart `image[]`)

The most common integration mistake is treating text-to-image and multi-image fusion as the same endpoint:

- **`POST /v1/images/generations`** is strictly for **text-to-image**.
- **`POST /v1/images/edits`** is required for **image-to-image, inpainting, and multi-image composition**.

Even when engineers switch to `/v1/images/edits`, two subtle payload bugs cause immediate 400 errors:

1. **Passing local file paths inside JSON**: A JSON body like `"images": ["/tmp/hero.png"]` cannot be read by a remote API gateway. Public URLs must be direct, publicly reachable image files (not HTML preview pages or authenticated cloud drive views), or full `data:image/png;base64,...` data URLs.
2. **Overwriting form keys in multipart uploads**: When uploading local PNG/JPEG/WebP files directly from disk, pass repeated `image[]` fields (repeated `image` fields are also accepted) so the server preserves your exact plate ordering (Plate 1 = subject identity, Plate 2 = outfit/product, Plate 3 = lighting/background).

Here is a clean Python 3.12 client that handles **both** public URL / data-URL JSON fusion and local `multipart/form-data` `image[]` uploads safely:

```python
from __future__ import annotations

import mimetypes
import os
from pathlib import Path
from typing import Any, Sequence

import httpx

BASE_URL = "https://lxmone.xyz/v1"
API_KEY = os.environ["LXMONE_API_KEY"]  # https://lxmone.xyz/register

ALLOWED_MIMES = {"image/png", "image/jpeg", "image/webp"}


def fuse_images_sync(
    *,
    model: str,
    prompt: str,
    source_urls: Sequence[str] | None = None,
    local_files: Sequence[str | Path] | None = None,
    size: str = "1024x1024",
    n: int = 1,
    response_format: str = "url",
    extra_params: dict[str, Any] | None = None,
    timeout_seconds: float = 180.0,
) -> dict[str, Any]:
    """Run synchronous /v1/images/edits via either JSON URLs or multipart image[] uploads."""
    if bool(source_urls) == bool(local_files):
        raise ValueError("Provide either source_urls OR local_files (not both, not neither)")

    # Zero automatic transport retries on paid POST endpoints to avoid duplicate charges
    transport = httpx.HTTPTransport(retries=0)
    timeout = httpx.Timeout(connect=15.0, read=timeout_seconds, write=60.0, pool=15.0)
    headers = {"Authorization": f"Bearer {API_KEY}"}

    with httpx.Client(transport=transport, timeout=timeout) as client:
        if source_urls:
            payload: dict[str, Any] = {
                "model": model,
                "prompt": prompt.strip(),
                "images": list(source_urls),
                "size": size,
                "n": n,
                "response_format": response_format,
            }
            if extra_params:
                payload.update(extra_params)

            resp = client.post(
                f"{BASE_URL}/images/edits",
                headers={**headers, "Content-Type": "application/json"},
                json=payload,
            )
            resp.raise_for_status()
            return resp.json()

        # Local disk upload path: use repeated image[] fields to preserve plate order
        data: dict[str, str] = {
            "model": model,
            "prompt": prompt.strip(),
            "size": size,
            "n": str(n),
            "response_format": response_format,
        }
        if extra_params:
            for k, v in extra_params.items():
                data[k] = str(v)

        handles = []
        multipart_files = []
        try:
            for idx, raw_path in enumerate(local_files or []):
                path = Path(raw_path)
                if not path.is_file():
                    raise FileNotFoundError(f"Reference image not found: {path}")
                mime, _ = mimetypes.guess_type(path.name)
                if mime not in ALLOWED_MIMES:
                    raise ValueError(f"Unsupported MIME {mime!r} for {path.name}; use PNG, JPEG, or WebP")
                fh = path.open("rb")
                handles.append(fh)
                multipart_files.append(("image[]", (f"plate_{idx + 1}_{path.name}", fh, mime)))

            # Never set Content-Type manually for multipart; httpx writes the boundary automatically
            resp = client.post(
                f"{BASE_URL}/images/edits",
                headers=headers,
                data=data,
                files=multipart_files,
            )
            resp.raise_for_status()
            return resp.json()
        finally:
            for fh in handles:
                fh.close()
```

Notice two intentional safeguards in the function above:
- **Never set `Content-Type: multipart/form-data` manually** — `httpx` generates the exact boundary token automatically.
- **Explicit `HTTPTransport(retries=0)`** — a network hiccup after the server already accepted the request will never trigger an accidental second bill.

---

## 3. Trap #2: Exact Pixel Dimensions (`gpt-image-2.6-exact`) & True RGBA Cutouts (`nano-banana-3`)

Even after multi-image fusion succeeds, two downstream layout bugs silently break automated e-commerce and UI pipelines:

1. **Pixel Drift**: Standard image models often snap a requested `1200x628` or `1080x1440` banner to the nearest internal latent bucket (e.g., `1024x576` or `1024x1360`). Downstream storefront uploaders either reject the asset or crop off product copy.
   - **Fix**: Route strict-dimension jobs to **`gpt-image-2.6-exact`** or **`gpt-image-2.5`**, which apply high-quality Lanczos scaling and centered cropping server-side so the returned image strictly matches your requested `size` in pixels (up to 4K).
2. **Post-Hoc Matting Halos**: Generating a product on a solid white background and running an open-source background remover afterwards frequently leaves white fringes around glass bottles, metallic wires, or fine hair.
   - **Fix**: Route transparent-asset jobs to **`nano-banana-3`**, which natively supports **true RGBA transparency**, **14 aspect ratios** (including ultra-wide `4:1` / `8:1` hero strips and tall `1:4` / `1:8` vertical ribbons), and native **1K / 2K / 4K / 8K** output with lossless upscaling.

Here is a lightweight routing helper that picks the right image model based on your pipeline requirements and verifies actual output dimensions and alpha channels with Pillow:

```python
from io import BytesIO
from PIL import Image


def choose_image_model(
    *,
    num_refs: int,
    needs_rgba: bool = False,
    needs_exact_pixels: bool = False,
    needs_8k: bool = False,
    stylized_editorial: bool = False,
) -> str:
    """Deterministic router across live lxmone.xyz image models."""
    if needs_rgba or needs_8k:
        return "nano-banana-3"
    if num_refs >= 6:
        if num_refs > 9:
            raise ValueError("seedream-5.5 supports up to 9 reference images per request")
        return "seedream-5.5"
    if needs_exact_pixels:
        return "gpt-image-2.6-exact"
    if stylized_editorial and num_refs <= 5:
        return "Midjourney-v8.2"
    if num_refs >= 2:
        return "seedream-5.5"
    return "gpt-image-2.6"


def verify_image_contract(image_bytes: bytes, *, expect_rgba: bool = False, expect_size: tuple[int, int] | None = None) -> dict[str, Any]:
    """Validate pixel dimensions and alpha channel before publishing downstream."""
    with Image.open(BytesIO(image_bytes)) as im:
        info = {"width": im.width, "height": im.height, "mode": im.mode, "format": im.format}
        if expect_rgba and "A" not in im.getbands():
            raise AssertionError(f"Expected RGBA alpha channel, got mode={im.mode}")
        if expect_size and (im.width, im.height) != expect_size:
            raise AssertionError(f"Pixel drift detected: expected {expect_size}, got {(im.width, im.height)}")
        return info
```

![4 Multi-Image API Failure Modes and Production Engineering Fixes](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-22/body_02_benchmark_en.png)

---

## 4. Trap #3: Long Multi-Ref Timeouts & Expiring URLs -> Async Image Tasks (`/v1/images/edits/async`)

Synchronous image calls work well for fast 1K text-to-image jobs, but two realities hit you at scale:

1. **Multi-plate 2K/4K renders take longer**: Fusing 5–9 high-resolution plates on `seedream-5.5`, `seedream-5.0-pro`, or `Midjourney-v8.2` can outlast aggressive reverse-proxy or serverless function timeouts.
2. **Synchronous upstream URLs are ephemeral**: Temporary `data[].url` links from upstream providers expire quickly and may suffer cross-region download instability.

The clean engineering fix is `lxmone.xyz`'s **asynchronous image task API**:

- **Submit text-to-image async**: `POST /v1/images/generations/async` (same JSON payload as `/v1/images/generations`)
- **Submit multi-image edit async**: `POST /v1/images/edits/async` (same JSON or multipart payload as `/v1/images/edits`)
- **Immediate response (`HTTP 202`)**:
  ```json
  {
    "task_id": "imgtask_01j...",
    "status": "processing",
    "poll_url": "/v1/images/tasks/imgtask_01j..."
  }
  ```
- **Poll every 3 seconds**: `GET /v1/images/tasks/{task_id}` (with the same API key)
- **Terminal states**: `processing` -> `completed` or `failed`.
- **Completed payload**: `image_url` holds the first image and `result.data[].url` lists all generated images (note: async mode does not return `b64_json`). Outputs are stored on `lxmone.xyz` with **key-free 12-hour signed URLs**, so your download worker never forwards your `Authorization: Bearer` header to an external storage host.

Below is a production-ready async runner with **local `.receipt.json` persistence** so even if your Python script or CI job crashes mid-poll, re-running resumes the existing `task_id` with **zero double-billing**:

```python
from __future__ import annotations

import json
import os
import time
from pathlib import Path
from typing import Any, Sequence

import httpx

BASE_URL = "https://lxmone.xyz/v1"
API_KEY = os.environ["LXMONE_API_KEY"]


def run_async_image_fusion(
    *,
    model: str,
    prompt: str,
    source_urls: Sequence[str],
    output_dir: str | Path,
    receipt_path: str | Path,
    size: str = "16:9",
    resolution: str = "2K",
    n: int = 1,
    poll_interval_sec: float = 3.0,
    max_wait_sec: float = 300.0,
) -> list[Path]:
    """Submit /v1/images/edits/async with crash-resumable receipt persistence and atomic downloads."""
    receipt_file = Path(receipt_path)
    out_dir = Path(output_dir)
    out_dir.mkdir(parents=True, exist_ok=True)
    receipt_file.parent.mkdir(parents=True, exist_ok=True)

    auth_headers = {"Authorization": f"Bearer {API_KEY}"}
    post_transport = httpx.HTTPTransport(retries=0)  # Never auto-retry paid POST submission

    # Step 1: Resume an existing task_id if a prior run crashed during polling
    task_id: str | None = None
    if receipt_file.is_file():
        saved = json.loads(receipt_file.read_text(encoding="utf-8"))
        task_id = saved.get("task_id")

    if not task_id:
        payload: dict[str, Any] = {
            "model": model,
            "prompt": prompt.strip(),
            "images": list(source_urls),
            "size": size,
            "resolution": resolution,
            "n": n,
        }
        with httpx.Client(transport=post_transport, timeout=httpx.Timeout(connect=15.0, read=60.0, write=30.0, pool=15.0)) as client:
            resp = client.post(
                f"{BASE_URL}/images/edits/async",
                headers={**auth_headers, "Content-Type": "application/json"},
                json=payload,
            )
            resp.raise_for_status()
            created = resp.json()
            task_id = str(created.get("task_id") or created.get("id") or "")
            if not task_id:
                raise RuntimeError(f"Async submit succeeded but returned no task_id: {created}")
            receipt_file.write_text(
                json.dumps({"task_id": task_id, "model": model, "submitted_at": time.time()}, indent=2),
                encoding="utf-8",
            )

    # Step 2: Idempotent GET polling every 3 seconds
    deadline = time.monotonic() + max_wait_sec
    completed_body: dict[str, Any] | None = None
    with httpx.Client(timeout=httpx.Timeout(connect=15.0, read=30.0, write=15.0, pool=15.0)) as client:
        while time.monotonic() < deadline:
            poll = client.get(f"{BASE_URL}/images/tasks/{task_id}", headers=auth_headers)
            if poll.status_code in (429, 502, 503, 504):
                time.sleep(poll_interval_sec * 2)
                continue
            poll.raise_for_status()
            body = poll.json()
            status = str(body.get("status", "")).lower()

            if status == "completed":
                completed_body = body
                break
            if status in ("failed", "error", "cancelled"):
                err = body.get("error") or body.get("message") or body
                raise RuntimeError(f"Async image task {task_id} failed: {err}")

            time.sleep(poll_interval_sec)

        if completed_body is None:
            raise TimeoutError(f"Task {task_id} still processing after {max_wait_sec}s; re-run to resume via {receipt_file}")

        # Step 3: Collect all signed URLs (key-free 12-hour retention) and download atomically
        urls: list[str] = []
        for item in (completed_body.get("result") or {}).get("data") or []:
            if isinstance(item, dict) and item.get("url"):
                urls.append(str(item["url"]))
        if not urls and completed_body.get("image_url"):
            urls.append(str(completed_body["image_url"]))
        if not urls:
            raise RuntimeError(f"Completed task {task_id} returned no image URLs: {completed_body}")

        saved_paths: list[Path] = []
        for idx, img_url in enumerate(urls, start=1):
            # Never send API Authorization headers when downloading signed CDN URLs
            dl = client.get(img_url, follow_redirects=True, timeout=120.0)
            dl.raise_for_status()
            dest = out_dir / f"{task_id}_{idx:02d}.png"
            tmp = dest.with_suffix(".png.part")
            tmp.write_bytes(dl.content)
            tmp.replace(dest)
            saved_paths.append(dest)

    receipt_file.unlink(missing_ok=True)
    return saved_paths
```

---

## 5. End-to-End 3-Plate Fusion -> Video Keyframe Recipe (cURL + Python)

In both short-drama production and e-commerce commercials, the highest-leverage pattern is **locking a master hero keyframe first with multi-plate image fusion**, then feeding that single locked frame into an image-to-video model (`seedance-2.5-flash`, `wan3.0-video`, or `minimax-h3-8s`):

1. **Plate 1 (Character / SKU Anchor)**: Front-facing character turnaround sheet or white-background studio product shot.
2. **Plate 2 (Outfit / Prop Swatch)**: Close-up garment texture, accessory, or packaging detail.
3. **Plate 3 (Location / Lighting Plate)**: Empty architectural set or lighting moodboard.

Here is the minimal `curl` equivalent to test **3-plate async fusion on `seedream-5.5`** from any terminal in 10 seconds:

```bash
# 1. Submit 3-plate multi-image fusion asynchronously (HTTP 202)
TASK_ID=$(curl -sS https://lxmone.xyz/v1/images/edits/async \
  -H "Authorization: Bearer $LXMONE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedream-5.5",
    "prompt": "Composite the explorer from image 1 wearing the cobalt jacket from image 2 inside the sunlit concrete atrium from image 3, crisp 50mm editorial photography, natural directional daylight",
    "images": [
      "https://example.com/plate1-character.png",
      "https://example.com/plate2-jacket.png",
      "https://example.com/plate3-atrium.png"
    ],
    "size": "16:9",
    "resolution": "2K",
    "n": 1
  }' | python3 -c "import sys, json; print(json.load(sys.stdin)['task_id'])")

# 2. Poll every 3 seconds until status == completed
curl -sS "https://lxmone.xyz/v1/images/tasks/${TASK_ID}" \
  -H "Authorization: Bearer $LXMONE_API_KEY"
```

And if you are uploading local product photos directly from disk instead of hosting them first, switch to `multipart/form-data` with repeated `image[]` fields:

```bash
curl -sS https://lxmone.xyz/v1/images/edits/async \
  -H "Authorization: Bearer $LXMONE_API_KEY" \
  -F "model=gpt-image-2.6-exact" \
  -F "prompt=Place the espresso tumbler from image 1 onto the travertine stone plinth from image 2 with soft Nordic studio rim lighting" \
  -F "image[]=@./plates/tumbler.png;type=image/png" \
  -F "image[]=@./plates/plinth.jpg;type=image/jpeg" \
  -F "size=1536x1024" \
  -F "n=1"
```

![Live Multi-Image Model Capacity and Zero-Subscription Integration Paths](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-22/body_03_detail_en.png)

---

## 6. Plug-and-Play Open-Source Ecosystem (MCP, ComfyUI & Live Catalog)

You do not need to rewrite this plumbing from scratch if you already work inside coding agents or ComfyUI:

- **Live Zero-Auth Model Catalog**: Fetch [lxmone.xyz/api/v1/docs/model-catalog](https://lxmone.xyz/api/v1/docs/model-catalog) (`GET`, no API key required) to inspect live availability and `max_reference_images` across all 98 active image, video, audio, and LLM models before routing.
- **Claude Code / Cursor / Cline MCP Server (MIT)**: Run `npx -y lxmone-mcp-server` ([github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server)) to generate fused keyframes and chain them straight into Seedance 2.5, Wan 3.0, or MiniMax H3 from your editor.
- **ComfyUI Official Registry Nodes (MIT)**: Run `comfy node install comfyui-wanyou-api` ([github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API)) to run zero-VRAM multi-image fusion and 21-node e-commerce / short-drama graphs even on an 8 GB laptop.
- **API Docs & Pay-As-You-Go Key**: Full interactive curl / JS / Python examples live at [lxmone.xyz/docs/](https://lxmone.xyz/docs/), and keys are pay-as-you-go with zero monthly subscription (Alipay from 10 CNY or on-chain USDT/USDC from $2) at [lxmone.xyz/register](https://lxmone.xyz/register).

---

*Transparency note: I maintain `lxmone.xyz`, `lxmone-mcp-server`, and `ComfyUI-WanYou-API`. Every model ID, reference limit, and wire payload in this guide was verified against the live catalog on `2026-12-22`.*
