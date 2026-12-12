Generating one impressive 8-second AI video clip is easy. Generating three consecutive 8-second shots of the same two characters in the same rainy alley—without their coat collars mutating, the lighting flipping from cyan to tungsten, or a jarring posture reset at every cut—is where most multi-shot AI short-drama pipelines break down.

The standard beginner approach is to feed the same static character sheet into three independent video jobs on a single model. That fails for two structural reasons:

1. **Spatial and lighting resets between shots**: Static character turnarounds tell the video model what a character looks like, not where their shoulders, hair, wet reflections, and camera horizon ended at frame 192 of Shot 1. By Shot 2, the background geometry and exposure drift noticeably.
2. **Single-model capability ceilings**: The video model that holds two faces and outfits rock-steady during a slow dramatic standoff (`seedance2.5-720s`) is not always the model you want for a chaotic handheld sprint turn (`wan3.0-video`), nor the one that locks an exact closing close-up frame with lip-synced dialogue (`minimax-h3-8s`).

The fix is a **3-model specialist relay anchored by decoded last-frame RGB tensors**: cast the scene once via multi-image fusion, generate Shot 1 on the strongest identity-locking model, extract its exact final RGB frame in pure Python, pass that frame directly into Shot 2's opening anchor, and converge Shot 2's tail frame into a pre-generated hero close-up on Shot 3.

Here is the exact wire-protocol architecture, pure-Python frame handoff, and runnable script behind our open-source 17-node ComfyUI workflow (`ComfyUI-WanYou-API` `v0.1.4`, now active on the official ComfyUI Registry).

---

## 1. The 4-Zone Relay Topology: Why Frame Handoff Beats Prompt Repetition

Repeating `"young female detective in deep navy high-collar trench coat, short black hair"` across ten prompts still leaves the video diffusion backbone free to re-sample collar buttons, coat length, and rain specular density on every clip. Wiring the **actual decoded final frame** (`last_frame`) of Shot `N` into the `reference_image` input of Shot `N+1` turns continuity from a prompt-engineering gamble into a hard pixel boundary condition.

![Last-Frame RGB Tensor Relay Across 3 Video Models (ComfyUI v0.1.4)](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-12/body_01_workflow_en.png)

In [`studio_short_drama_director_pipeline.json`](https://github.com/wyun100/ComfyUI-WanYou-API/blob/main/examples_en/studio_short_drama_director_pipeline.json) (17 nodes, 18 links, 4 groups, zero third-party custom node dependencies), the graph splits cleanly into four stages:

1. **Casting Desk (`POST /v1/images/generations` + `POST /v1/images/edits`)**: Generate three clean source plates—Asset A (Lead Detective 3-view sheet via `gpt-image-2`), Asset B (Antagonist sheet via `gpt-image-2`), and Asset C (empty rainy neon cobblestone alley via `seedream-5.0-pro`)—then fuse all three in one multipart edit call into a single two-shot opening anchor keyframe.
2. **Shot 1 — Identity-Locked Standoff (`seedance2.5-720s`)**: Feed the two-shot anchor frame into Seedance 2.5 to render a slow, stable push-in standoff. Because Seedance 2.5 excels at preserving multi-subject faces and wardrobe geometry, it establishes ground-truth motion lighting for both characters.
3. **Shot 2 — High-Dynamics Pursuit (`wan3.0-video`)**: Wire Shot 1's decoded `last_frame` tensor directly into Shot 2's `reference_image`. Wan 3.0 picks up at the exact pose, wetness, and color temperature where Shot 1 ended, executing a sharp pivot and handheld chase down the alley.
4. **Shot 3 — Dual-Boundary Convergence + Synced Dialogue (`minimax-h3-8s`)**: Wire Shot 2's `last_frame` into `reference_image` (opening frame) and wire a dedicated `gpt-image-2` closing hero close-up into `last_frame_image` (closing frame). MiniMax H3 smoothly decelerates the chase directly into the locked close-up while generating synchronized lip movement and cobblestone rain foley.

---

## 2. Wire-Protocol Matrix: One Unified Endpoint, Three Incompatible Image Encodings

Even when all three video families sit behind one unified gateway (`POST https://lxmone.xyz/v1/videos`, documented at [lxmone.xyz/docs/](https://lxmone.xyz/docs/)), each model family expects a slightly different payload encoding for inline reference frames. Getting these three details wrong is the fastest way to hit `400 Bad Request` in production:

| Shot Role | Model ID | Endpoint | Inline Frame Wire Format | Critical Schema Quirks |
| :--- | :--- | :--- | :--- | :--- |
| **Shot 1 (Identity Lock)** | `seedance2.5-720s` | `POST /v1/videos` | `assets: [{ type: "image", data_base64: "<RAW_B64>" }]` | **Rejects** `data:image/jpeg;base64,` prefixes! Must strip data-URI header and ensure prompt contains `@image1`. |
| **Shot 2 (Chase Motion)** | `wan3.0-video` | `POST /v1/videos` | `image_url: "data:image/jpeg;base64,<RAW_B64>"` | Accepts full JPEG data URI directly; uses `duration` (`4`–`30`s) and `aspect_ratio`. |
| **Shot 3 (Dual Boundary + Speech)** | `minimax-h3-8s` | `POST /v1/videos` | `image_url` (start) + `last_frame_image` (end) as data URIs | Uses `seconds` (`2`–`8`s) alongside `first_frame` / `last_frame_image` for deterministic end-frame landing + native audio. |
| **Anchor & Closing Plates** | `gpt-image-2` / `seedream-5.0-pro` | `POST /v1/images/edits` | `multipart/form-data` (`image[]` files) | Preserves face/coat details across 1–3 input plates (`1024x1536` vertical or `1536x1024` sheet). |

![Single-Model Prompting vs 3-Model PyAV Last-Frame Tensor Relay](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-12/body_02_benchmark_en.png)

---

## 3. Pure-Python Last-Frame Extraction (And Why We Dropped `ffmpeg` Subprocesses in `v0.1.4`)

In our earlier `ComfyUI-WanYou-API` releases (`0.1.0`–`0.1.3`), extracting the final frame from a downloaded MP4 fell back to calling `ffmpeg` via Python's `subprocess.run`. That immediately triggered ComfyUI Official Registry's static security scanner (`any-code-execute` + `any-folder-access`) and flagged the package.

In **`v0.1.4`** (which passed automated checks and is now `NodeVersionStatusActive` on the official Comfy Registry), we eliminated `subprocess`, `shutil`, and `tempfile` completely and implemented a pure-Python decoding chain inside [`nodes.py`](https://github.com/wyun100/ComfyUI-WanYou-API/blob/main/nodes.py) (`PyAV` -> `OpenCV` -> `imageio.v3`):

```python
def _extract_preview_frames(video_path: str, max_frames: int = 16):
    """Extract evenly sampled preview frames + exact final frame in pure Python."""
    try:
        import av  # Ships with standard ComfyUI environments

        decoded = []
        with av.open(video_path) as container:
            stream = next((s for s in container.streams if s.type == "video"), None)
            if stream is not None:
                for frame in container.decode(stream):
                    decoded.append(frame.to_image().convert("RGB"))
        if decoded:
            total = len(decoded)
            indices = sorted(set(int(i) for i in np.linspace(0, max(0, total - 1), min(max_frames, total))))
            return [decoded[idx] for idx in indices], decoded[-1]
    except Exception:
        pass
    # Fallback to cv2.VideoCapture, then imageio.v3.imiter...
```

The returned `decoded[-1]` PIL image is normalized to `float32` in `[0.0, 1.0]` with shape `[1, H, W, 3]` (`_pil_list_to_tensor`) and emitted on the `last_frame` output pin of `WanYouVideoGenerate`. Because ComfyUI treats every `IMAGE` wire as `[B, H, W, 3]`, you can drag one cable from Shot 1's `last_frame` straight into Shot 2's `reference_image`—with zero intermediate disk juggling and zero external shell binaries.

---

## 4. Three Production Gotchas We Hit While Building the Relay

Before running this in a batch pipeline, watch out for three subtle edge cases:

1. **The 1-Frame Duplicate Boundary Stutter**: When Shot 2 starts from the exact final frame of Shot 1, naively concatenating `shot1.mp4 + shot2.mp4 + shot3.mp4` duplicates the boundary frame twice (`frame_192_of_shot1 == frame_0_of_shot2`), causing a subtle 40–80ms micro-freeze at every cut. When stitching final MP4s offline, trim the first frame of every downstream clip (`trim=start_frame=1,setpts=PTS-STARTPTS`) before concatenating.
2. **Never Auto-Retry `POST /v1/videos` on Read Timeouts**: Submitting a video job allocates cloud GPU credits immediately. If your HTTP client times out waiting for the response or hits a transient socket drop, auto-retrying `POST` creates duplicate orphan renders and double-bills your balance. Always separate non-blocking submission (`POST /v1/videos` -> persist `task_id`) from idempotent polling (`GET /v1/videos/{task_id}`, honoring `429 Retry-After` and treating `409` as a transient lock).
3. **Keep API Keys Out of Shared Workflow JSONs**: Never embed your `sk-...` key inside a `.json` workflow you plan to share on GitHub or Hugging Face. In `ComfyUI-WanYou-API v0.1.4`, save your key on a single line in `ComfyUI/user/lxmone_api_key.txt` (zero environment-variable scanning, zero secret leakage in exported graphs).

---

## 5. Runnable Python Script: 3-Model Last-Frame Relay Over One API

If you prefer orchestrating the same 3-model relay from CI or a backend service without opening ComfyUI, the standalone Python 3.10+ script below runs the entire 3-shot chain (`seedance2.5-720s` -> `wan3.0-video` -> `minimax-h3-8s`), extracts each shot's closing RGB frame with `av` (PyAV) + `Pillow`, and saves resumable local checkpoints:

```python
#!/usr/bin/env python3
"""3-Model AI Short-Drama Continuity Relay: Seedance 2.5 -> Wan 3.0 -> MiniMax H3.

Dependencies: pip install requests pillow av
Set LXMONE_API_KEY="sk-..." (create a pay-as-you-go key at https://lxmone.xyz/register)
"""

from __future__ import annotations

import base64
import io
import os
import time
from pathlib import Path
from typing import Any, Dict

import av
import requests
from PIL import Image

API_BASE = "https://lxmone.xyz/v1"
API_KEY = os.environ["LXMONE_API_KEY"].strip()
OUT_DIR = Path("./relay_outputs")
OUT_DIR.mkdir(parents=True, exist_ok=True)


def pil_to_raw_b64(img: Image.Image, quality: int = 92) -> str:
    buf = io.BytesIO()
    img.convert("RGB").save(buf, format="JPEG", quality=quality)
    return base64.b64encode(buf.getvalue()).decode("ascii")


def extract_last_frame(mp4_path: Path) -> Image.Image:
    """Decode exact closing RGB frame in pure Python (no subprocess)."""
    last_img: Image.Image | None = None
    with av.open(str(mp4_path)) as container:
        stream = next(s for s in container.streams if s.type == "video")
        for frame in container.decode(stream):
            last_img = frame.to_image().convert("RGB")
    if last_img is None:
        raise RuntimeError(f"No decodable video frames found in {mp4_path}")
    return last_img


def submit_and_download(payload: Dict[str, Any], out_mp4: Path) -> Path:
    if out_mp4.is_file() and out_mp4.stat().st_size > 10_000:
        print(f"[SKIP] Cached clip found: {out_mp4}")
        return out_mp4

    headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}
    # Single non-retried POST to prevent accidental double-billing
    resp = requests.post(f"{API_BASE}/videos", headers=headers, json=payload, timeout=60)
    resp.raise_for_status()
    body = resp.json()
    task_id = body.get("id") or (body.get("data") or {}).get("id")
    if not task_id:
        raise RuntimeError(f"Missing task_id in response: {body}")
    print(f"[SUBMITTED] {payload['model']} -> task_id={task_id}")

    deadline = time.time() + 600
    while time.time() < deadline:
        poll = requests.get(f"{API_BASE}/videos/{task_id}", headers=headers, timeout=30)
        if poll.status_code == 429:
            wait = int(poll.headers.get("Retry-After", "8"))
            time.sleep(min(wait, 20))
            continue
        if poll.status_code == 409:
            time.sleep(6)
            continue
        poll.raise_for_status()
        state = poll.json()
        data = state.get("data") if isinstance(state.get("data"), dict) else state
        status = str(data.get("status", "")).lower()

        if status in {"completed", "succeeded", "success"}:
            video_url = data.get("video_url") or (data.get("output") or {}).get("video_url")
            if video_url:
                media = requests.get(video_url, timeout=120)
            else:
                media = requests.get(f"{API_BASE}/videos/{task_id}/content", headers=headers, timeout=120)
            media.raise_for_status()
            out_mp4.write_bytes(media.content)
            print(f"[DONE] Saved {out_mp4} ({len(media.content) // 1024} KB)")
            return out_mp4

        if status in {"failed", "error", "canceled"}:
            raise RuntimeError(f"Task {task_id} failed: {data}")
        time.sleep(8)

    raise TimeoutError(f"Task {task_id} still running; resume polling without re-submitting.")


def run_three_model_relay(anchor_frame_path: Path, closing_closeup_path: Path) -> None:
    anchor_b64 = pil_to_raw_b64(Image.open(anchor_frame_path))
    closing_uri = f"data:image/jpeg;base64,{pil_to_raw_b64(Image.open(closing_closeup_path))}"

    # Shot 1: Seedance 2.5 (raw base64 inside assets[] + explicit @image1 prompt tag)
    shot1_mp4 = submit_and_download(
        {
            "model": "seedance2.5-720s",
            "prompt": (
                "Using @image1 as reference, keep both characters' faces and exact navy trench coat "
                "and black wool overcoat consistent. Rain splashes across wet cobblestones during a "
                "slow dramatic push-in standoff."
            ),
            "aspect_ratio": "9:16",
            "duration": 8,
            "assets": [{"type": "image", "data_base64": anchor_b64}],
        },
        OUT_DIR / "shot_01_seedance_standoff.mp4",
    )

    # Extract exact tail frame of Shot 1 -> encode as data URI for Wan 3.0
    shot1_tail = extract_last_frame(shot1_mp4)
    shot1_tail.save(OUT_DIR / "shot_01_tail.jpg", quality=95)
    shot1_tail_uri = f"data:image/jpeg;base64,{pil_to_raw_b64(shot1_tail)}"

    # Shot 2: Alibaba Wan 3.0 (high-dynamics pursuit turn)
    shot2_mp4 = submit_and_download(
        {
            "model": "wan3.0-video",
            "prompt": (
                "Seamlessly continue the exact outfits and rainy neon alley from the opening frame. "
                "The antagonist pivots abruptly and sprints deeper into the alley; the detective "
                "accelerates into pursuit, trench coat flaring dynamically, intense handheld tracking."
            ),
            "aspect_ratio": "9:16",
            "duration": 8,
            "image_url": shot1_tail_uri,
        },
        OUT_DIR / "shot_02_wan_chase.mp4",
    )

    # Extract exact tail frame of Shot 2 -> dual-boundary MiniMax H3 finale with synced speech
    shot2_tail = extract_last_frame(shot2_mp4)
    shot2_tail.save(OUT_DIR / "shot_02_tail.jpg", quality=95)
    shot2_tail_uri = f"data:image/jpeg;base64,{pil_to_raw_b64(shot2_tail)}"

    submit_and_download(
        {
            "model": "minimax-h3-8s",
            "prompt": (
                "Decelerate smoothly from the opening chase frame into the exact closing close-up as "
                "the detective halts beneath a neon sign and speaks with synchronized lip movement: "
                "'There is nowhere left to run. We settle this tonight.' Crisp rain on cobblestones "
                "and distant low thunder."
            ),
            "aspect_ratio": "9:16",
            "seconds": 8,
            "image_url": shot2_tail_uri,
            "last_frame_image": closing_uri,
        },
        OUT_DIR / "shot_03_minimax_finale.mp4",
    )


if __name__ == "__main__":
    run_three_model_relay(Path("two_shot_anchor.jpg"), Path("detective_closing_closeup.jpg"))
```

---

## 6. Try the Pre-Built 17-Node ComfyUI Workflow or MCP Server

All node code, workflow graphs, and protocol adapters described above are MIT open-source:

- **ComfyUI Official Registry (`v0.1.4`, `NodeVersionStatusActive`)**:
  ```bash
  comfy node install comfyui-wanyou-api
  ```
  - GitHub Source: [https://github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API)
  - 1-Click Pure-English 4-Workflow ZIP (`v0.1.4`, includes the 17-node 3-model short-drama relay + 21-node e-commerce detail suite): [Download `ComfyUI-WanYou-4-Studio-Workflows.zip`](https://github.com/wyun100/ComfyUI-WanYou-API/releases/download/v0.1.4/ComfyUI-WanYou-4-Studio-Workflows.zip)
- **MCP Server + Agent Skill for Claude Code / Cursor / Cline**:
  ```bash
  npx -y lxmone-mcp-server
  ```
  - GitHub Source: [https://github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server)
- **API Specification & Pay-as-You-Go Key**: Read the full protocol docs at [https://lxmone.xyz/docs/](https://lxmone.xyz/docs/) or create a pay-as-you-go account (Alipay CNY or on-chain USDT/USDC, zero monthly subscription) at [https://lxmone.xyz/register](https://lxmone.xyz/register). If you prefer arranging keyframes and shot nodes visually in a browser instead of local ComfyUI, you can also explore [wyyl.pro](https://wyyl.pro/).
