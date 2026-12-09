If you have wired more than two AI video models into a production backend, coding agent, or ComfyUI graph this year, you have probably hit the same wall: every model family disagrees on the HTTP endpoint, duration field name, aspect ratio format, and whether inline base64 images are accepted or rejected with HTTP `400`.

While building two MIT-licensed open-source clients—[`lxmone-mcp-server`](https://github.com/wyun100/lxmone-mcp-server) (for Claude Desktop, Cursor, Claude Code, and Cline) and [`ComfyUI-WanYou-API`](https://github.com/wyun100/ComfyUI-WanYou-API) (for zero-VRAM ComfyUI cloud workflows)—on top of the unified [`lxmone.xyz`](https://lxmone.xyz/) multimodal gateway, we had to normalize **five incompatible upstream video protocols**, prevent **MCP 60-second stdio timeouts from double-billing users**, and chain **lossless decoded last-frame tensors** across specialist models without face drift.

This post breaks down the exact wire-protocol matrix, the four `HTTP 400` traps that eat hours of debugging, our resilient async polling state machine, and a complete copy-pasteable Python script to chain a 2-shot Seedance 2.5 -> MiniMax H3 relay from your terminal.

---

## 1. The Wire-Protocol Fragmentation Matrix (And 4 Silent HTTP 400 Traps)

Even behind an OpenAI-style base URL (`https://lxmone.xyz/v1`), upstream multimodal video models still enforce strict per-family payload contracts. Here is the exact matrix implemented in [`wanyou_client.py`](https://github.com/wyun100/ComfyUI-WanYou-API/blob/main/wanyou_client.py):

| Model Family | Example Model IDs | Endpoint | Duration Key | Aspect / Size Key | Reference Media Schema | Inline Base64? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Seedance 2.5 Native Assets** | `seedance2.5-720s`, `seedance2.5-480s`, `seedance2.5-720c` | `POST /v1/videos` | `duration` (`5..30`) | `size` (`"9:16"`, `"16:9"`) | `assets: [{category, data_base64 \| url}]` | **Yes (raw base64 only)** |
| **MiniMax H3 Tiered Audio-Video** | `minimax-h3-8s`, `minimax-h3-15s`, `minimax-h3-30s` | `POST /v1/videos` | `seconds` (`2..8`, `15`, `30`) | `aspect_ratio` + `resolution` | `first_frame` + `last_frame` (`8s` tier) or `reference_images` | **Yes (`data:image/jpeg;base64,...`)** |
| **Alibaba Wan 3.0** | `wan3.0-video` vs `wan3-720` | `POST /v1/videos` | `duration` (`wan3.0-video`) vs `seconds >= 15` (`wan3-720`) | `aspect_ratio` + `resolution` | `reference_images` vs `reference_image_urls` | **`wan3.0-video`: Yes / `wan3-720`: URL only** |
| **Kling 4.0 / MegaBy** | `kling-4.0`, `seedance2.5d` | `POST /v1/videos` | `duration` (`3..30`) | `ratio` + `resolution` | camelCase `referenceImages`, `referenceVideos`, `referenceAudios` | **No (public HTTPS URLs only)** |
| **Grok Imagine Video 1.5** | `grok-imagine-video-1.5-fast`, `grok-imagine-video-1.5-lite` | `POST /v1/videos/generations` | `seconds` (`4..15`) | `size` (`"720x1280"`) + `aspect_ratio` | `reference_images: [{url, role}]` (`first_frame` or `reference_image`) | **No (public HTTPS URLs only)** |

### Four Non-Obvious `HTTP 400` Traps We Fixed in Production

1. **Seedance 2.5 `data_base64` rejects `data:` URI prefixes AND demands `@image1` prompt tokens**:
   Passing `"data:image/jpeg;base64,/9j/4AAQ..."` inside `assets[].data_base64` fails immediately. You must strip everything up to and including the first comma. Worse, if you attach 2 images and 1 audio clip in `assets` without explicitly referencing `@image1`, `@image2`, and `@audio1` inside `prompt`, the upstream validator rejects the request. Both our Python and TypeScript clients run a regex check and prepend missing `@imageN` / `@videoN` / `@audioN` tokens automatically before sending.
2. **MiniMax H3 uses `seconds` (not `duration`) and unlocks exact start-to-end transitions on `8s`**:
   Sending `"duration": 8` to `minimax-h3-8s` silently ignores your length or triggers schema rejection. On the `8s` tier, passing both `first_frame` and `last_frame` as `data:image/jpeg;base64,...` data URIs locks the opening and closing compositions while synthesizing synchronized dialogue and ambient foley audio.
3. **URL-only vs inline-base64 splits within the same vendor family**:
   `wan3.0-video` accepts inline base64 tensors directly from local disks or ComfyUI pins, whereas `wan3-720` and `kling-4.0` reject inline base64 and demand public HTTPS URLs (`reference_image_urls` and `referenceImages`, respectively). Failing fast on the client side with a clear error saves both upload bandwidth and wasted debugging cycles.
4. **Multipart `/v1/images/edits` field naming (`image[]` vs `image`)**:
   When fusing 3 reference plates (hero sheet + rival sheet + environment plate) into a single anchor keyframe via `POST /v1/images/edits`, `gpt-image-2` and `seedream-5.0-pro` expect repeated multipart fields named `image[]`, whereas `gpt-image-2a` expects singular `image` when a single source image is uploaded.

---

## 2. Architecture: Specialist Multi-Model Relay Instead of One-Model-Fits-All

A single video model almost never wins every shot in a multi-shot sequence. A model tuned for slow facial fidelity collapses during rapid camera tracking, while an action-heavy model drifts on character wardrobe or cannot align spoken dialogue to exact start/end frames.

In our studio reference pipelines, we split each scene into **four specialized stages** rather than fighting one model with 10 retries:

![Studio AI Short-Drama 3-Model Director Pipeline in ComfyUI](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-09/body_01_workflow_en.png)

1. **Anchor Keyframe Fusion (`gpt-image-2` / `seedream-5.0-pro` via multipart `/v1/images/edits`)**:
   Before spending any video credits, fuse up to 3 reference images (protagonist turnaround + secondary character + location lighting plate) into one locked `1024x1536` or `1536x1024` starting keyframe. Locking costume geometry, lighting direction, and framing at the image stage cuts downstream video retries by more than half.
2. **Shot 1 — Identity & Wardrobe Lock (`seedance2.5-720s`)**:
   Strongest at preserving face structure, fabric texture, and subtle micro-expressions across establishing shots (`5-8s`).
3. **Shot 2 — High-Motion Camera & Action (`wan3.0-video`)**:
   Receives Shot 1's decoded `last_frame` RGB tensor directly in memory—no lossy intermediate re-compression—to carry kinetic camera movement, cloth physics, and chase choreography cleanly.
4. **Shot 3 — Synced Dialogue & Exact Ending (`minimax-h3-8s`)**:
   Takes Shot 2's final frame as `first_frame` and an optional locked closing plate as `last_frame`, generating spoken lines and room tone natively without a separate lip-sync pass.

![Multimodal Specialist Routing Matrix via lxmone.xyz](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-09/body_02_benchmark_en.png)

> **Why this avoids "telephone-game face drift"**: If you chain 4 shots purely by feeding each clip's last frame into the next clip with no reference anchor, facial landmarks degrade exponentially by Shot 3. Pairing `last_frame` continuity with a shared anchor reference plate (or locking Shot 3's `last_frame` back to a `gpt-image-2` closing keyframe) keeps character identity stable across the entire edit.

---

## 3. Solving MCP 60s Stdio Timeouts & Zero-Double-Billing Async Polling

Integrating video generation into an MCP server (`@modelcontextprotocol/sdk` over `stdio`) exposes a classic distributed-systems failure mode:

- Claude Desktop, Cursor, and Cline enforce tool-execution timeouts around **60 seconds**.
- Generating a 720p/1080p multimodal video clip reliably takes **45 to 180 seconds**.
- If a single MCP tool submits `POST /v1/videos` and blocks until the MP4 finishes, the host kills the stdio call mid-flight. The LLM then sees a timeout error, assumes the request failed, and **calls `generate_video` a second time—double-billing the user** while the original cloud job keeps running as an orphan.

### The Two-Phase Non-Blocking Contract + Safe Polling State Machine

We split video generation into two orthogonal MCP tools and enforce strict idempotency boundaries:

1. **`POST /v1/videos` (`generate_video`) NEVER auto-retries on client read timeout**:
   The submit call only creates the async job and returns `{ task_id, status: "queued" }` in under 2 seconds. Because it returns immediately, the coding agent never hits a stdio timeout and persists `task_id` in conversation context.
2. **`GET /v1/videos/{task_id}` (`get_video_task`) retries defensively on every non-terminal status**:
   - `HTTP 429`: Honor the `Retry-After` header (minimum 5-15s floor) and keep polling.
   - `HTTP 409`: Transient upstream lock while the job transitions between queue and worker; sleep `poll_interval` and retry.
   - `status == "unverified"`: Upstream gateway reconciliation hold—halt polling, return the `task_id` to the caller, and **explicitly forbid blind re-submission** so credits are never charged twice.
   - `status in ("completed", "succeeded")`: Attempt fast CDN download from `metadata.direct_url` first; if the signed URL expires or fails, automatically fall back to authenticated `GET /v1/videos/{task_id}/content` with `Authorization: Bearer <key>`.
3. **Zero-Auth Live Model Discovery (`60s` TTL cache)**:
   Instead of hardcoding stale model IDs into tool enums, `list_multimodal_models` fetches `GET https://lxmone.xyz/api/v1/docs/model-catalog` with zero authentication required and caches active capabilities (`resolutions`, `min_seconds`, `max_seconds`, `aspect_ratios`) for 60 seconds.

### Install `lxmone-mcp-server` in 15 Seconds

Published on **npm** (`lxmone-mcp-server`), the **Official MCP Registry** (`io.github.wyun100/lxmone-mcp-server`), and **Glama** (Grade A):

```json
{
  "mcpServers": {
    "lxmone": {
      "command": "npx",
      "args": ["-y", "lxmone-mcp-server"],
      "env": {
        "LXMONE_API_KEY": "sk-your-key-from-lxmone-xyz"
      }
    }
  }
}
```

Or install in one line for **Claude Code CLI** or as a zero-dependency **Agent Skill (`SKILL.md`)**:

```bash
# Claude Code MCP
claude mcp add lxmone -e LXMONE_API_KEY=sk-your-key -- npx -y lxmone-mcp-server

# Standalone Agent Skill (Claude Code / Codex / OpenCode / Antigravity)
npx skills add wyun100/lxmone-mcp-server
```

---

## 4. Complete Runnable Python Script: 2-Shot Frame-Chained Video Relay

Prefer calling the REST API directly from Python without MCP or ComfyUI? Drop the script below into `chain_two_shots.py` (`pip install requests pillow av`). It submits Shot 1 on **`seedance2.5-720s`** (stripping `data:` prefix and tagging `@image1`), polls safely with `429`/`409`/`unverified` handling, decodes the final frame in memory using PyAV, and relays it as `first_frame` into **`minimax-h3-8s`** with native dialogue:

```python
#!/usr/bin/env python3
"""2-shot multi-model relay: Seedance 2.5 -> last-frame decode -> MiniMax H3 dialogue."""

import base64
import io
import os
import time
from pathlib import Path

import av
import requests
from PIL import Image

BASE_URL = "https://lxmone.xyz/v1"
API_KEY = os.environ["LXMONE_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}


def img_to_raw_b64(img: Image.Image, quality: int = 92) -> str:
    buf = io.BytesIO()
    img.convert("RGB").save(buf, format="JPEG", quality=quality)
    return base64.b64encode(buf.getvalue()).decode("ascii")


def extract_last_frame(mp4_bytes: bytes) -> Image.Image:
    last_pil = None
    with av.open(io.BytesIO(mp4_bytes)) as container:
        for frame in container.decode(video=0):
            last_pil = frame.to_image()
    if last_pil is None:
        raise RuntimeError("No video frames decoded from MP4")
    return last_pil.convert("RGB")


def submit_and_download(payload: dict, out_path: Path, poll_sec: float = 10.0) -> bytes:
    # Never auto-retry POST on read timeout to avoid double-billing.
    r = requests.post(f"{BASE_URL}/videos", headers=HEADERS, json=payload, timeout=120)
    r.raise_for_status()
    body = r.json()
    task_id = body.get("id") or body.get("task_id") or (body.get("data") or {}).get("id")
    print(f"[submitted] model={payload['model']} task_id={task_id}")

    while True:
        q = requests.get(f"{BASE_URL}/videos/{task_id}", headers={"Authorization": f"Bearer {API_KEY}"}, timeout=60)
        if q.status_code == 429:
            time.sleep(max(10, int(q.headers.get("Retry-After", "15") or "15")))
            continue
        if q.status_code == 409:
            time.sleep(poll_sec)
            continue
        q.raise_for_status()
        data = q.json()
        status = str(data.get("status", "")).lower()

        if status in ("completed", "succeeded"):
            direct = (data.get("metadata") or {}).get("direct_url") or data.get("video_url") or ""
            mp4 = b""
            if direct.startswith(("http://", "https://")) and not direct.endswith("/content"):
                dl = requests.get(direct, timeout=300)
                if dl.ok and len(dl.content) > 1024:
                    mp4 = dl.content
            if not mp4:
                dl = requests.get(
                    f"{BASE_URL}/videos/{task_id}/content",
                    headers={"Authorization": f"Bearer {API_KEY}"},
                    timeout=300,
                )
                dl.raise_for_status()
                mp4 = dl.content
            out_path.write_bytes(mp4)
            print(f"[saved] {out_path} ({len(mp4) / 1024 / 1024:.2f} MB)")
            return mp4
        if status in ("failed", "unverified"):
            raise RuntimeError(f"Task {task_id} stopped with status={status}: {data.get('error')}")
        time.sleep(poll_sec)


if __name__ == "__main__":
    # Shot 1: Seedance 2.5 requires raw data_base64 (no data: prefix) + @image1 tag
    hero_b64 = img_to_raw_b64(Image.open("detective_keyframe.png"))
    shot1_bytes = submit_and_download(
        {
            "model": "seedance2.5-720s",
            "prompt": "Using @image1 as reference, keep the detective coat and face consistent, slow 35mm push-in through neon rain.",
            "duration": 8,
            "size": "9:16",
            "assets": [{"category": "image", "data_base64": hero_b64}],
        },
        Path("shot_01_seedance.mp4"),
    )

    # Extract final frame in memory and relay directly into MiniMax H3 with synced dialogue
    bridge_b64 = img_to_raw_b64(extract_last_frame(shot1_bytes))
    submit_and_download(
        {
            "model": "minimax-h3-8s",
            "prompt": "Continue smoothly from the opening frame. The detective stops under a flickering streetlamp, looks up, and says calmly: 'We are not alone.' Rain patters on wet asphalt.",
            "seconds": 8,
            "aspect_ratio": "9:16",
            "resolution": "720p",
            "first_frame": f"data:image/jpeg;base64,{bridge_b64}",
            "generate_audio": True,
        },
        Path("shot_02_minimax_h3.mp4"),
    )
```

---

## 5. Zero-VRAM ComfyUI Graphs (`comfy node install comfyui-wanyou-api`)

If you prefer visual node graphs over scripts—and want to run Seedance 2.5, Wan 3.0, MiniMax H3, Kling 4.0, and GPT-Image-2 inside ComfyUI even on an 8 GB laptop—install the custom node pack directly from the **ComfyUI Official Registry**:

```bash
comfy node install comfyui-wanyou-api
```

Inside [`examples/`](https://github.com/wyun100/ComfyUI-WanYou-API/tree/main/examples), we shipped **4 zero-third-party-dependency JSON graphs** (validated in CI for LiteGraph link integrity and zero overlapping node boxes):

- **`ecommerce_white_bg_detail_page_suite.json` (21 nodes · 24 links · 4 groups)**: Takes 1 white-background product image and fans out into a 6-screen `1024x1536` commercial detail suite (Hero KV, Model Wear, Macro Craft, Lifestyle Scene, 3-Angle Spec Grid, Luxury Giftbox) plus an automatic 6-screen consistency preview wall.
- **`studio_short_drama_director_pipeline.json` (17 nodes · 18 links · 4 groups)**: Fuses 3 reference plates into a hero keyframe, then wires `[1, H, W, 3]` `float32` `last_frame` tensors directly from `seedance2.5-720s` -> `wan3.0-video` -> `minimax-h3-8s`.
- **`ecommerce_one_to_three_video_pipeline.json` (16 nodes · 14 links · 4 groups)**: Turns 1 product photo + 1 model photo into 3 parallel 9:16 vertical ad cuts.
- **`short_drama_two_shot_workflow.json` (4 nodes)**: 30-second minimal API smoke test.

---

## Source Code & Live Documentation (MIT Licensed)

- **MCP Server + Agent Skill**: [github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server) · [npm package](https://www.npmjs.com/package/lxmone-mcp-server) · [Glama MCP Directory](https://glama.ai/mcp/servers/wyun100/lxmone-mcp-server)
- **ComfyUI Nodes & 4 Studio Workflows**: [github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API) · [ComfyUI Official Registry](https://registry.comfy.org/nodes/comfyui-wanyou-api)
- **Unified Multimodal Gateway & Live Catalog**: [lxmone.xyz](https://lxmone.xyz/) · [API Documentation](https://lxmone.xyz/docs/) · Live zero-auth catalog: `https://lxmone.xyz/api/v1/docs/model-catalog`
- **Prefer a browser-based infinite canvas instead of local ComfyUI?** Try [wyyl.pro](https://wyyl.pro/).

If you run into another model family's payload quirk or want a specific ComfyUI workflow graph added to `examples/`, open an issue or PR on GitHub!
