Silent AI video clips look impressive in a Twitter loop, right up until you drop them into a real timeline.

Two problems hit every creative engineering team the moment they build multi-shot scenes or commercial edits:

1. **The A-to-B continuity gap**: Standard image-to-video anchors your opening frame, then wanders wherever diffusion momentum takes it — so the clip ends at the wrong camera angle or lighting state for the next planned cut.
2. **The post-production sound tax**: Bolting separate TTS tracks, ambient beds, and manually timed foley effects onto silent video introduces 150–400ms audio drift and kills the realism of footsteps, pouring liquid, clinking glass, and spoken lines.

**MiniMax H3** tackles both bottlenecks natively in a single generation pass — synthesizing synchronized audio and video together while exposing dedicated tiers for **exact `first_frame` + `last_frame` transitions** (`minimax-h3-8s` with optional `48fps` interpolation up to `2K`), **15-second rich multimodal beats** (`minimax-h3-15s`), and **seamless 30-second two-act sequences** (`minimax-h3-30s`).

In this guide, we walk through the exact live API contracts across all 5 active MiniMax H3 tiers, a copy-paste Python client with receipt-based safe polling, ComfyUI wiring, and when to pair H3 alongside **Seedance 2.5** and **Wan 3.0**.

![3 MiniMax H3 Production Modes and 4-Step Workflow](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-20/body_01_workflow_en.png)

---

## 1. Choosing the Right MiniMax H3 Tier (Live Catalog Specs)

One common mistake developers make is treating "MiniMax H3" as a single monolithic model string. In production on `lxmone.xyz`, MiniMax H3 is exposed as **five active specialized tiers** (verified live via zero-auth `GET https://lxmone.xyz/api/v1/docs/model-catalog`), each with distinct duration bounds, resolution ceilings, and reference-media limits:

| Live Model ID | Endpoint | Duration | Resolution / Aspect | Reference Limits | Best Production Use Case |
|---|---|---|---|---|---|
| **`minimax-h3-8s`** | `POST /v1/videos` | `2–8s` (default `8s`) | `480p / 720p / 1080p / 2K`, 6 ratios (`16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`) or custom `<=1440px` | Up to 8 images, 3 videos, 3 audio clips (`<=14` total) | **Exact `first_frame` + `last_frame` transitions**, `sampler_steps` (`8` draft / `20` final), `48fps` smooth motion, crisp foley |
| **`minimax-h3-15s`** | `POST /v1/videos` | `2–15s` (default `15s`) | Fixed `1344x768` (`16:9`) or `768x1344` (`9:16`) | Up to 7 images, 3 videos, 3 audio clips (`<=13` total) | **Longer spoken dialogue, café/street ambience, product demos** with synced native audio |
| **`minimax-h3-30s`** | `POST /v1/videos` | Fixed `30s` (`15s+15s`) | Fixed `1184x672` (`16:9`) or `672x1184` (`9:16`) | Up to 9 images, 3 videos, 3 audio clips (`<=15` total) | **Continuous two-act mini-scenes** — split the prompt into two 15s halves with a standalone `---` line |
| **`minimax-h3-b`** | `POST /v1/videos/generations` | `3–15s` | `480p / 720p / 1080p / 2K` (`16:9`, `9:16`) | Requires `1–9` reference images (I2V only) | Protocol B multi-image consistency batch jobs |
| **`minimax-h3-c`** | `POST /v1/videos/generations` | `3–15s` | `480p / 720p / 1080p / 2K` (`16:9`, `9:16`) | Requires `1–9` reference images + up to `3` audio clips | Protocol B image + reference audio track synthesis |

Two subtle details save hours of debugging:
- **Native audio is built directly into `minimax-h3-8s`, `minimax-h3-15s`, and `minimax-h3-30s`**: you do not need to bolt on an extra TTS service just to get footsteps, room tone, espresso steam, or spoken dialogue. Describe the soundscape directly inside your prompt (and optionally attach up to 3 reference audio clips for voice/acoustic grounding).
- **Per-request transparent billing**: `minimax-h3-8s`, `15s`, and `30s` are billed per successful request, which makes budgeting batch storyboards deterministic before you hit submit.

---

## 2. Exact First-to-Last Frame Transitions with `minimax-h3-8s`

When cutting from a dark rain-slicked street exterior (Frame A) into a warm amber jazz club doorway (Frame B), open-ended I2V usually drifts off-axis halfway through the camera move.

By generating **both anchor plates first** via `POST /v1/images/edits` (using `gpt-image-2` or `seedream-5.0-pro` so the protagonist's coat, hair, and proportions stay locked across both plates) and passing them as `first_frame` and `last_frame` into `minimax-h3-8s`, you constrain both endpoints of the latent trajectory.

### Two-Pass Speed Trick: Draft at `sampler_steps=8`, Hero at `sampler_steps=20` + `48fps`

Because `minimax-h3-8s` accepts `sampler_steps` (`8` or `20`) and `48fps` interpolation, never burn final 2K/20-step passes while you are still tuning camera choreography:
1. Run blocking passes with `sampler_steps: 8` at `720p` to verify the physical path between `first_frame` and `last_frame` plus audio timing.
2. Once the motion curve and sound cues land cleanly, flip to `sampler_steps: 20`, `resolution: "1080p"`, and `fps: 48` for buttery slow-motion or smooth dolly transitions.

### Complete Python Implementation (`httpx` + Receipt-Safe Resume)

```python
from __future__ import annotations

import base64
import hashlib
import json
import os
import time
from pathlib import Path
from typing import Any

import httpx

BASE_URL = "https://lxmone.xyz/v1"
API_KEY = os.environ["LXMONE_API_KEY"]  # https://lxmone.xyz/register


def encode_image_data_uri(path: str) -> str:
    ext = Path(path).suffix.lower()
    mime = "image/jpeg" if ext in {".jpg", ".jpeg"} else "image/webp" if ext == ".webp" else "image/png"
    b64 = base64.b64encode(Path(path).read_bytes()).decode("ascii")
    return f"data:{mime};base64,{b64}"


def run_minimax_h3_transition(
    *,
    first_frame_path: str,
    last_frame_path: str,
    prompt: str,
    output_mp4: str,
    seconds: int = 8,
    aspect_ratio: str = "16:9",
    resolution: str = "1080p",
    sampler_steps: int = 20,
    fps: int = 48,
) -> Path:
    """Submit a minimax-h3-8s first/last-frame native AV transition with receipt resume."""
    if not (2 <= seconds <= 8):
        raise ValueError("minimax-h3-8s supports 2-8 integer seconds")

    payload: dict[str, Any] = {
        "model": "minimax-h3-8s",
        "prompt": prompt,
        "seconds": seconds,
        "aspect_ratio": aspect_ratio,
        "resolution": resolution,
        "sampler_steps": sampler_steps,
        "fps": fps,
        "first_frame": encode_image_data_uri(first_frame_path),
        "last_frame": encode_image_data_uri(last_frame_path),
    }

    fingerprint = hashlib.sha256(
        json.dumps(
            {k: v for k, v in payload.items() if k not in {"first_frame", "last_frame"}}
            | {"first": Path(first_frame_path).name, "last": Path(last_frame_path).name},
            sort_keys=True,
        ).encode("utf-8")
    ).hexdigest()

    out_path = Path(output_mp4)
    receipt_path = Path(f"{output_mp4}.h3_receipt.json")
    headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

    with httpx.Client(timeout=120.0) as client:
        task_id: str | None = None
        if receipt_path.is_file():
            saved = json.loads(receipt_path.read_text(encoding="utf-8"))
            if saved.get("fingerprint") == fingerprint and saved.get("task_id"):
                task_id = saved["task_id"]

        if not task_id:
            resp = client.post(f"{BASE_URL}/videos", headers=headers, json=payload)
            resp.raise_for_status()
            body = resp.json()
            data = body.get("data") if isinstance(body.get("data"), dict) else body
            task_id = data.get("id") or data.get("task_id")
            if not task_id:
                raise RuntimeError(f"No task_id in response: {body}")
            # Persist task_id immediately so network drops resume polling without double-billing
            receipt_path.write_text(
                json.dumps({"task_id": task_id, "fingerprint": fingerprint}, indent=2),
                encoding="utf-8",
            )

        poll_headers = {"Authorization": f"Bearer {API_KEY}"}
        while True:
            st = client.get(f"{BASE_URL}/videos/{task_id}", headers=poll_headers)
            st.raise_for_status()
            sbody = st.json()
            sdata = sbody.get("data") if isinstance(sbody.get("data"), dict) else sbody
            status = str(sdata.get("status", "")).lower()

            if status in {"completed", "succeeded", "success"}:
                meta = sdata.get("metadata") if isinstance(sdata.get("metadata"), dict) else {}
                direct_url = meta.get("direct_url") or sdata.get("video_url") or sdata.get("url")
                if direct_url:
                    # Never leak Bearer auth header to external CDN storage hosts
                    dl = client.get(direct_url, follow_redirects=False)
                else:
                    dl = client.get(f"{BASE_URL}/videos/{task_id}/content", headers=poll_headers)
                dl.raise_for_status()
                if dl.content[4:8] != b"ftyp":
                    raise RuntimeError("Downloaded payload is not a valid MP4 container")
                out_path.parent.mkdir(parents=True, exist_ok=True)
                tmp = out_path.with_suffix(".mp4.part")
                tmp.write_bytes(dl.content)
                tmp.replace(out_path)
                receipt_path.unlink(missing_ok=True)
                return out_path

            if status in {"failed", "error", "cancelled", "canceled"}:
                receipt_path.unlink(missing_ok=True)
                raise RuntimeError(f"MiniMax H3 task {task_id} {status}: {sdata.get('error')}")

            time.sleep(8)
```

Notice how the prompt should explicitly describe **both visual transition and diegetic audio** so the model aligns the soundscape to physical motion:

```text
Smooth 35mm dolly-in following the musician from the wet alley doorway into the warm amber jazz club vestibule. Raindrops tapping on asphalt fade behind the heavy oak door as it clicks shut; warm upright bass and soft muffled saxophone swell inside as golden tungsten light washes across his wool coat.
```

![MiniMax H3 Live Tier Matrix vs Silent Video Pipelines](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-20/body_02_benchmark_en.png)

---

## 3. Writing Seamless 30-Second Two-Act Prompts with `minimax-h3-30s`

If you need a continuous 30-second commercial story beat or narrative sequence without splicing multiple clips together, `minimax-h3-30s` renders two seamlessly joined 15-second acts (`15s + 15s`, `1184x672` landscape or `672x1184` vertical) in a single request.

The syntax rule from the live contract is simple but strict: **separate Act 1 and Act 2 with a standalone `---` line**, and explicitly keep your subject and audio cues continuous across the seam:

```python
two_act_prompt = """Act 1 (0-15s): Wide anamorphic establishing shot of a solitary cliffside lighthouse at late golden hour. Heavy Atlantic waves crash rhythmically against wet basalt rocks below while wind hums steadily across the grass. Camera glides smoothly forward toward the lantern room.
---
Act 2 (15-30s): Seamless push through the glass gallery as twilight clouds deepen to obsidian blue. A heavy brass switch clicks loudly; the Fresnel lens ignites with a warm golden hum and sweeps a bright amber beam across the dark ocean horizon."""

payload_30s = {
    "model": "minimax-h3-30s",
    "prompt": two_act_prompt,
    "seconds": 30,
    "aspect_ratio": "16:9",
}
```

### Prompting Tips That Prevent Audio & Motion Smear
- **Separate foreground foley from background room tone**: naming one crisp transient sound (*"brass switch clicks"*, *"milk pitcher taps oak counter"*) plus one continuous bed (*"soft espresso machine hiss"*, *"distant surf"*) yields noticeably cleaner separation than vague labels like *"cinematic audio"*.
- **Keep spoken dialogue concise**: for `minimax-h3-8s`, cap dialogue at ~12–16 English words (about 2 words/second) so pacing stays natural and never clips before the end frame.
- **Pair H3 with specialized engines on multi-model pipelines**: use **`seedance2.5-720s`** when strict multi-reference character sheets (`@image1` + `@image2`) dominate the shot, **`wan3.0-video`** for slow-motion macro product physics, and **`minimax-h3-8s` / `15s` / `30s`** whenever frame-locked transitions, dialogue, or synchronized foley carry the cut.

![MiniMax H3 Live Capabilities & Integration Paths](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-20/body_03_detail_en.png)

---

## 4. Running MiniMax H3 Inside ComfyUI & AI Coding Agents

You do not have to maintain custom glue scripts to use MiniMax H3 inside visual workflows or coding agents:

- **ComfyUI (Official ComfyUI-Manager & Registry `v0.2.0`)**: Search **`WanYou`** inside ComfyUI-Manager or run `comfy node install comfyui-wanyou-api` ([wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API)). Wire your start and end `LoadImage` nodes into the WanYou Video node and select `minimax-h3-8s` or `minimax-h3-15s` — zero local GPU VRAM required.
- **Claude Code / Cursor / Cline (MCP Server)**: Run `npx -y lxmone-mcp-server` ([wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server), now indexed on **TensorBlock MCP Index**). The server queries `GET /api/v1/docs/model-catalog` dynamically so every active H3 tier, Seedance 2.5 variant, and Wan 3.0 endpoint stays synced automatically.
- **Live API Docs & Model Catalog**: [https://lxmone.xyz/docs](https://lxmone.xyz/docs)
- **Pay-As-You-Go API Key**: [https://lxmone.xyz/register](https://lxmone.xyz/register) (transparent pay-per-use billing with zero monthly subscription; top up via Alipay from 10 CNY or on-chain USDT/USDC from $2).

*Disclosure: I maintain `lxmone.xyz`, `ComfyUI-WanYou-API`, and `lxmone-mcp-server`. All request payloads, duration bounds, and reference ceilings above were verified directly against the live zero-auth `/api/v1/docs/model-catalog` endpoint.*
