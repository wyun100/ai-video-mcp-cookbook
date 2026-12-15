Feed a raw white-background product photo straight into a single image-to-video model and ask for a TikTok Shop commercial, and you run into three predictable production failures within the first five renders:

1. **SKU geometry and colorway drift**: Asking a video diffusion model to simultaneously invent human hands, reconstruct a sunlit kitchen, and preserve an exact bottle silhouette causes warped droppers, melted proportions, and shifting specular colors by frame 24.
2. **The "floating cutout" lighting wall**: Dropping an unlit white-background PNG into a lifestyle video prompt leaves harsh synthetic edges because the video model never computed bounced environmental reflections or contact shadows on the product first.
3. **The single-model specialization ceiling**: The model that locks a fashion model's face and hand grip during a 3-second scroll-stopping hook is rarely the same model that delivers rock-solid macro orbital glass physics or native synchronized ambient foley audio.

Performance creative teams solve this by **splitting commercial production into two decoupled stages**: lock the SKU geometry and lighting in **three `1024x1536` portrait keyframes** using multipart image-editing models (`gpt-image-2` and `seedream-5.0-pro`), then fan those three verified plates out in parallel across **three specialized video models** (`seedance2.5-720s` / `seedance-2.0-fast`, `wan3.0-video`, and `minimax-h3-8s`).

With [`ComfyUI-WanYou-API`](https://github.com/wyun100/ComfyUI-WanYou-API) (`v0.1.5`) now **officially merged into ComfyUI-Manager** (as well as active on the Official ComfyUI Registry), you can install the node pack in one click inside ComfyUI's GUI, drag in the open-source 16-node workflow `ecommerce_one_to_three_video_pipeline.json`, and render all three 9:16 commercial tracks from one product photo and one model photo—using **0 MB of local CUDA VRAM**.

---

## 1. Anatomy of the 16-Node 1-to-3 Parallel ComfyUI Workflow

Instead of forcing one prompt to do three different jobs, `examples_en/ecommerce_one_to_three_video_pipeline.json` splits the canvas into **4 functional groups across 16 nodes** with zero third-party custom node dependencies (only core ComfyUI nodes + `ComfyUI-WanYou-API`):

![16-Node Parallel 9:16 Commercial Video Factory: 3 Specialized Model Tracks](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-15/body_01_workflow_en.png)

### Group 1 — White-Bg Product & Model Inputs (Nodes 1–3)
- **Node 2 (`LoadImage`)**: Loads your clean `product_white_bg.png` SKU photo.
- **Node 3 (`LoadImage`)**: Loads `model_reference.png` (a real brand talent photo or approved studio model portrait).

### Group 2 — Parallel 3-Camera Commercial Keyframes (Nodes 4–6)
Before touching a single video second, three `WanYouImageGenerate` nodes synthesize exact `1024x1536` (`9:16`-ready) plates via `POST /v1/images/edits` (`multipart/form-data`):
- **Node 4 (`Cam A Keyframe - Model Handheld Hook`, `gpt-image-2`)**: Fuses `image_1` (product) + `image_2` (model) into a bright studio medium close-up with the model holding the exact SKU toward the camera.
- **Node 5 (`Cam B Keyframe - Macro Texture Hero`, `seedream-5.0-pro`)**: Takes `image_1` (product only) and places it onto a dark rippled stone plinth with studio rim highlights and water droplets—eliminating any white-background cutout look.
- **Node 6 (`Cam C Keyframe - Sunlit Lifestyle Scene`, `gpt-image-2`)**: Fuses `image_1` (product) + `image_2` (model) beside a sunlit French cafe window with warm afternoon bokeh and natural shadows baked directly onto the product.

### Group 3 — Parallel 3-Track 9:16 Video Fan-Out (Nodes 7–9)
Each `WanYouVideoGenerate` node receives its locked `1024x1536` plate as `reference_image` and dispatches to the engine tuned for that shot role:
- **Node 7 (`Video A`, `seedance2.5-720s` or `seedance-2.0-fast`)**: Renders the **3-second opening hook** (`9:16`, `720p`, `8s`). Seedance's native `@image1` reference mechanism keeps both the model's facial identity and the handheld SKU silhouette tight while the talent lifts and tilts the product.
- **Node 8 (`Video B`, `wan3.0-video`)**: Renders the **macro orbital push-in** (`9:16`, `720p`, `8s`). Alibaba Wan 3.0 excels at smooth mechanical camera arcs, specular light glides, and droplet highlights without bending hard glass or metal edges.
- **Node 9 (`Video C`, `minimax-h3-8s`)**: Renders the **sunlit lifestyle shot with native synchronized audio** (`9:16`, `720p`, `8s`, `generate_audio: true`), outputting authentic afternoon ambient foley alongside gentle hair and foliage motion.

### Group 4 — Keyframe Archive & 3-Track Preview Wall (Nodes 10–16)
- **Nodes 10–12 (`SaveImage`)**: Archive the three verified keyframes (`wanyou_ecom/01_hook_kf`, `02_macro_kf`, `03_scene_kf`) so you can reuse them as static TikTok/Meta carousel ads or thumbnail covers.
- **Nodes 13–15 (`PreviewImage`)**: Display evenly sampled frames decoded via pure-Python `PyAV` from each downloaded MP4 (`ComfyUI/output/wanyou_videos/`).
- **Node 16 (`WanYouModelCatalog`)**: Queries `GET https://lxmone.xyz/api/v1/docs/model-catalog` (zero auth, 60-second cache) so your model list stays synced whenever new models launch or older tiers retire.

---

## 2. Wire-Protocol Matrix & Real API Traps to Avoid

Most custom e-commerce automation scripts fail not on prompt quality, but on subtle wire-protocol mismatches across image editing and video engines. Here is the exact live contract verified against [https://lxmone.xyz/docs/](https://lxmone.xyz/docs/):

| Stage & Role | Live Model ID | Endpoint & Wire Format | Reference Payload Field | Common Integration Trap |
| :--- | :--- | :--- | :--- | :--- |
| **Cam A & C Keyframes** | `gpt-image-2` / `gpt-image-2.6` | `POST /v1/images/edits` (`multipart/form-data`) | `image[]` (up to 3 binary PNG/JPEG parts) | Sending JSON image URLs to `/v1/images/generations` silently ignores source photos |
| **Cam B Macro Plate** | `seedream-5.0-pro` | `POST /v1/images/edits` (`multipart/form-data`) | `image[]` (supports multi-ref studio edits) | Passing local filesystem paths inside JSON fails server-side; upload bytes via multipart |
| **Track A Hero Hook** | `seedance2.5-720s` / `480s` | `POST /v1/videos` (`JSON`) | `assets: [{"category":"image","data_base64":"..."}]` + `size: "9:16"` | Omitting `@image1` in prompt or leaving `data:image/jpeg;base64,` prefix causes HTTP 400 |
| **Track A Fast Drafts** | `seedance-2.0-fast` / `seedance-2.0` | `POST /v1/videos` (`JSON`) | `reference_images` (up to 9 refs), `duration: 4..15` | Exceeding `15s` max duration on `seedance-2.0*` triggers validation errors |
| **Track B Macro Orbit** | `wan3.0-video` | `POST /v1/videos` (`JSON`) | `reference_images: ["data:image/jpeg;base64,..."]`, `duration`, `aspect_ratio` | Confusing `size` (`9:16`) with `aspect_ratio` drops vertical framing |
| **Track C Lifestyle + SFX** | `minimax-h3-8s` / `15s` | `POST /v1/videos` (`JSON`) | `reference_images` (or `first_frame` + `last_frame`), `seconds`, `generate_audio: true` | Sending `duration` instead of `seconds` on H3 tier models causes parameter rejection |

![Single-Model Image-to-Video vs. 3-Model Split Ad Pipeline](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-15/body_02_benchmark_en.png)

### Three Production Gotchas Caught in Testing
1. **Never send reference edits to `/v1/images/generations`**: Text-to-image uses JSON `POST /v1/images/generations`, whereas SKU-preserving edits and model+product fusion must hit `POST /v1/images/edits` using `multipart/form-data` with field `image[]` (and singular `image` only when calling `gpt-image-2a` with a single source file).
2. **Always strip data-URI headers for Seedance 2.5 `assets`**: Models in the native-assets group (`seedance2.5-480s`, `seedance2.5-720s`, `seedance2.5-720c`) expect raw base64 inside `assets[].data_base64` with `@image1` explicitly referenced in `prompt`. Passing a `data:image/jpeg;base64,` prefix causes upstream rejection.
3. **Never auto-retry `POST /v1/videos` on client read timeouts**: A slow gateway response can still queue a GPU render on the server. Write `{job_key, task_id, model}` to a local JSONL journal immediately after `POST` succeeds, and resume polling on `GET /v1/videos/{task_id}` (falling back to Bearer `GET /v1/videos/{task_id}/content` if a signed CDN link expires).

---

## 3. Two-Tier Ad Testing Cadence & 1-Click ComfyUI-Manager Setup

Paid media buyers rarely ship the first prompt—they test hooks before scaling resolution. A two-tier cadence cuts wasted render spend dramatically:

- **Tier 1 (Creative Blocking Pass)**: Lock all 3 keyframes first (cheaper to re-roll an image than an 8-second video!). Then run Track A on `seedance-2.0-fast` or `seedance2.5-480s` (`duration = 5`) to verify hand motion, product tilt, and pacing in under a minute.
- **Tier 2 (Paid Ad Winner Pass)**: Once the framing passes creative review, switch Track A to `seedance2.5-720s` (or `seedance-2.0` up to 1080p), keep Track B on `wan3.0-video`, and render Track C on `minimax-h3-8s` with synced ambient sound.

![Two-Tier Ad Testing Cost Blueprint & 1-Click ComfyUI-Manager Setup](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-15/body_03_detail_en.png)

### Installing in Under 2 Minutes (Official ComfyUI-Manager)
Because `ComfyUI-WanYou-API` (`v0.1.5`) is now officially merged into **ComfyUI-Manager**, you no longer need manual `git clone` steps:

1. Open **ComfyUI** -> click **Manager** -> **Custom Nodes Manager** -> search **`WanYou`** -> click **Install** and restart ComfyUI. *(Or via CLI: `comfy node install comfyui-wanyou-api`.)*
2. Create a pay-as-you-go account and API key (`sk-...`) at [https://lxmone.xyz/register](https://lxmone.xyz/register) — zero monthly subscription; supports Alipay starting from 10 CNY or on-chain USDT/USDC (BSC, Base, Arbitrum, Polygon) starting from $2. Full live pricing and protocol specs are published at [https://lxmone.xyz/docs/](https://lxmone.xyz/docs/).
3. Save your key on a single line in `ComfyUI/user/lxmone_api_key.txt` so exported `.json` workflows remain 100% secret-free.
4. Download [`ComfyUI-WanYou-4-Studio-Workflows.zip`](https://github.com/wyun100/ComfyUI-WanYou-API/releases/download/v0.1.4/ComfyUI-WanYou-4-Studio-Workflows.zip) and drag `ecommerce_one_to_three_video_pipeline.json` onto the ComfyUI canvas.

---

## 4. Headless Parallel Python Batch Runner (CI / Agency Automation)

If you process 20+ SKUs a week and want headless batch execution outside the ComfyUI GUI, save this self-contained Python 3 script (`run_1_to_3_ecom_batch.py`). It executes the exact same two-stage 1-to-3 pipeline in parallel with crash-safe `.ecom_video_tasks.jsonl` journaling, `429 Retry-After` handling, and `/content` download fallback:

```python
#!/usr/bin/env python3
"""1 white-bg product photo + 1 model photo -> 3 parallel 9:16 TikTok/Reels videos."""

from __future__ import annotations

import argparse
import base64
import json
import os
import time
from concurrent.futures import ThreadPoolExecutor, as_completed
from pathlib import Path
from typing import Any, Dict, List, Tuple

import requests

BASE_URL = "https://lxmone.xyz/v1"
JOURNAL_PATH = Path(".ecom_video_tasks.jsonl")


def load_journal() -> Dict[str, Dict[str, Any]]:
    records: Dict[str, Dict[str, Any]] = {}
    if not JOURNAL_PATH.is_file():
        return records
    for line in JOURNAL_PATH.read_text(encoding="utf-8").splitlines():
        if line.strip():
            item = json.loads(line)
            records[item["job_key"]] = item
    return records


def save_journal(job_key: str, task_id: str, model: str) -> None:
    with JOURNAL_PATH.open("a", encoding="utf-8") as fh:
        fh.write(json.dumps({"job_key": job_key, "task_id": task_id, "model": model}) + "\n")


def multipart_edit_keyframe(
    api_key: str,
    model: str,
    prompt: str,
    source_files: List[Path],
    out_path: Path,
) -> Path:
    """Stage 1: Lock SKU geometry via multipart POST /v1/images/edits at 1024x1536."""
    files = []
    handles = []
    try:
        for idx, p in enumerate(source_files[:3]):
            fh = p.open("rb")
            handles.append(fh)
            files.append(("image[]", (f"src_{idx + 1}{p.suffix or '.png'}", fh, "image/png")))
        resp = requests.post(
            f"{BASE_URL}/images/edits",
            headers={"Authorization": f"Bearer {api_key}"},
            data={"model": model, "prompt": prompt, "size": "1024x1536", "n": "1"},
            files=files,
            timeout=180,
        )
        resp.raise_for_status()
    finally:
        for fh in handles:
            fh.close()

    item = resp.json()["data"][0]
    if item.get("b64_json"):
        out_path.write_bytes(base64.b64decode(item["b64_json"]))
    else:
        dl = requests.get(item["url"], timeout=120)
        dl.raise_for_status()
        out_path.write_bytes(dl.content)
    return out_path


def submit_or_resume_video(
    api_key: str,
    job_key: str,
    payload: Dict[str, Any],
    out_mp4: Path,
    journal: Dict[str, Dict[str, Any]],
) -> Tuple[str, Path]:
    """Stage 2: Non-retried POST /v1/videos + crash-safe GET polling + /content fallback."""
    headers = {"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"}
    if job_key in journal:
        task_id = journal[job_key]["task_id"]
    else:
        created = requests.post(f"{BASE_URL}/videos", headers=headers, json=payload, timeout=120)
        created.raise_for_status()
        body = created.json()
        task_id = body.get("id") or body.get("task_id") or body["data"]["id"]
        save_journal(job_key, task_id, payload["model"])

    deadline = time.time() + 1200
    while time.time() < deadline:
        poll = requests.get(
            f"{BASE_URL}/videos/{task_id}",
            headers={"Authorization": f"Bearer {api_key}"},
            timeout=60,
        )
        if poll.status_code == 429:
            time.sleep(max(5, int(poll.headers.get("Retry-After", "15"))))
            continue
        if poll.status_code == 409:
            time.sleep(10)
            continue
        poll.raise_for_status()
        data = poll.json()
        status = str(data.get("status", "")).lower()

        if status in ("completed", "succeeded"):
            direct = (data.get("metadata") or {}).get("direct_url") or data.get("video_url") or ""
            if direct.startswith("https://") and not direct.endswith("/content"):
                r = requests.get(direct, timeout=300)
                if r.ok and len(r.content) > 1024:
                    out_mp4.write_bytes(r.content)
                    return task_id, out_mp4
            r = requests.get(
                f"{BASE_URL}/videos/{task_id}/content",
                headers={"Authorization": f"Bearer {api_key}"},
                timeout=300,
            )
            r.raise_for_status()
            out_mp4.write_bytes(r.content)
            return task_id, out_mp4

        if status in ("failed", "unverified"):
            raise RuntimeError(f"Track {job_key} ({task_id}) halted with status={status}: {data}")
        time.sleep(10)

    raise TimeoutError(f"Timed out polling {task_id}; re-run script to resume without re-billing.")


def main() -> None:
    parser = argparse.ArgumentParser(description="1 SKU photo -> 3 parallel 9:16 commercial videos")
    parser.add_argument("--product", type=Path, required=True, help="White-background SKU image")
    parser.add_argument("--model-ref", type=Path, required=True, help="Model portrait reference image")
    parser.add_argument("--outdir", type=Path, default=Path("./ecom_batch_out"))
    parser.add_argument("--draft", action="store_true", help="Use seedance-2.0-fast 5s for fast Hook blocking")
    args = parser.parse_args()

    api_key = os.environ.get("LXMONE_API_KEY", "").strip()
    if not api_key:
        raise SystemExit("Set LXMONE_API_KEY first (get one at https://lxmone.xyz/register)")
    args.outdir.mkdir(parents=True, exist_ok=True)
    journal = load_journal()

    # Stage 1: Generate 3 locked 1024x1536 keyframes in parallel
    kf_specs = [
        ("01_hook_kf.png", "gpt-image-2", [args.product, args.model_ref],
         "Preserve exact shape and colorway of image 1. Model from image 2 smiles holding product toward lens in a bright modern studio, crisp vertical 9:16 commercial hero frame."),
        ("02_macro_kf.png", "seedream-5.0-pro", [args.product],
         "Reproduce every material detail of image 1 on dark rippled stone with crystal water droplets and golden rim studio lighting, vertical 9:16 luxury commercial photography."),
        ("03_lifestyle_kf.png", "gpt-image-2", [args.product, args.model_ref],
         "Preserve product design from image 1 while model from image 2 uses the product beside a sunlit cafe window in warm afternoon light, authentic editorial lifestyle frame."),
    ]
    keyframes: Dict[str, Path] = {}
    with ThreadPoolExecutor(max_workers=3) as pool:
        futs = {
            pool.submit(multipart_edit_keyframe, api_key, m, pr, srcs, args.outdir / fname): fname
            for fname, m, srcs, pr in kf_specs
        }
        for fut in as_completed(futs):
            fname = futs[fut]
            keyframes[fname] = fut.result()
            print(f"[OK] Keyframe ready: {keyframes[fname]}")

    # Encode locked plates for Stage 2
    b64_hook = base64.b64encode(keyframes["01_hook_kf.png"].read_bytes()).decode("ascii")
    uri_macro = "data:image/png;base64," + base64.b64encode(keyframes["02_macro_kf.png"].read_bytes()).decode("ascii")
    uri_life = "data:image/png;base64," + base64.b64encode(keyframes["03_lifestyle_kf.png"].read_bytes()).decode("ascii")

    hook_payload: Dict[str, Any] = (
        {
            "model": "seedance-2.0-fast",
            "prompt": "The model gently lifts and tilts the product toward the camera with a warm smile, crisp studio lighting.",
            "duration": 5,
            "aspect_ratio": "9:16",
            "resolution": "480p",
            "reference_images": [f"data:image/png;base64,{b64_hook}"],
        }
        if args.draft
        else {
            "model": "seedance2.5-720s",
            "prompt": "Using @image1 as reference, preserve product appearance and model identity. Model gently lifts and tilts the product toward the lens with a natural smile.",
            "duration": 8,
            "size": "9:16",
            "assets": [{"category": "image", "data_base64": b64_hook}],
        }
    )

    video_jobs = [
        ("track_a_hook", hook_payload, args.outdir / "01_hook.mp4"),
        (
            "track_b_macro",
            {
                "model": "wan3.0-video",
                "prompt": "Smooth macro orbital push-in around the reference product, specular highlights gliding cleanly across glass and droplets, zero geometry warping.",
                "duration": 8,
                "aspect_ratio": "9:16",
                "resolution": "720p",
                "reference_images": [uri_macro],
            },
            args.outdir / "02_macro.mp4",
        ),
        (
            "track_c_lifestyle",
            {
                "model": "minimax-h3-8s",
                "prompt": "Model naturally uses the product beside the sunlit cafe window with gentle breeze and warm afternoon ambient cafe soundscape.",
                "seconds": 8,
                "aspect_ratio": "9:16",
                "resolution": "720p",
                "generate_audio": True,
                "reference_images": [uri_life],
            },
            args.outdir / "03_lifestyle.mp4",
        ),
    ]

    with ThreadPoolExecutor(max_workers=3) as pool:
        futs = {
            pool.submit(submit_or_resume_video, api_key, jk, pl, out, journal): jk
            for jk, pl, out in video_jobs
        }
        for fut in as_completed(futs):
            tid, mp4_path = fut.result()
            print(f"[OK] Rendered {futs[fut]} ({tid}) -> {mp4_path}")


if __name__ == "__main__":
    main()
```

### Prefer Agent-Driven or Visual Canvas Production?
- **Claude Code / Cursor / Codex**: Run `npx -y lxmone-mcp-server` ([GitHub](https://github.com/wyun100/lxmone-mcp-server)) or install the zero-dependency Agent Skill (`npx skills add wyun100/lxmone-mcp-server --skill lxmone-multimodal`) to trigger live model discovery, multipart keyframe edits, and video polling directly from chat.
- **Browser Infinite Canvas**: If your team wants collaborative storyboarding and batch media review without managing local ComfyUI installs, see [https://wyyl.pro/](https://wyyl.pro/).
- **Get Started**: Grab a pay-as-you-go API key at [https://lxmone.xyz/register](https://lxmone.xyz/register) and browse live model capabilities at [https://lxmone.xyz/docs/](https://lxmone.xyz/docs/).
