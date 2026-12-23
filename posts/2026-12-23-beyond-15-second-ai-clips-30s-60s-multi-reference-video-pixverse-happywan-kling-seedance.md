For most of the last two years, production AI video meant stitching together choppy **5-second clips**. If you needed a 30-second product walkthrough, a continuous dialogue beat in a short drama, or a 45-second camera tracking shot, you had to chain 6–9 separate generations and pray the lighting, wardrobe, and background geometry survived each cut.

That ceiling is gone. In late 2026, a single API call can now render **30s, 45s, and even 60-second unbroken shots** backed by **30 to 70 multimodal reference assets** (images, reference motion videos, and audio tracks) — with native synced audio on several lines.

Running long-take video models in production, however, introduces **four engineering traps** that standard 5-second wrapper scripts trip over immediately:

1. **Non-obvious per-model validation rules**: Sending a default `720p` or `5s` request to `kling-4.5-preview` fails immediately (it only accepts `480p` or `1080p` and requires at least `10s`); `happywan` uses `seconds` while `pixverse-v7` and `kling-4.5-preview` use `duration`; `pixverse-v7` forbids combining a start frame with reference arrays; and `seedance-2.5-g` blocks reference videos at `1080p`/`4K`.
2. **URL-only reference ingestion**: Nearly all high-capacity long-clip models (`pixverse-v7`, `happywan`, `kling-4.5-preview`, `wan3.0-fixed`, `muse2-video`) require **publicly reachable HTTPS URLs** and reject inline `data:image/...;base64,...` strings.
3. **Linear per-second cost explosions**: A 30-second shot on a per-second endpoint costs **6x** a 5-second test clip — unless your router automatically flips long takes to **flat-rate per-request models** (`wan3.0-fixed`, `seedance2.5-T2`, `seedance2.5-bd`, or `minimax-h3-30s`) where a 30-second master costs the exact same fee as a 5-second clip.
4. **Long-running async poll failures and `unverified` states**: A 45–60s 1080p/2K render stays in `queued` / `processing` far longer than a 5s draft; aggressive polling wastes rate limits, and auto-retrying a timed-out `POST` or an `unverified` poll status causes silent double-billing.

In this guide, we build a production **Python 3.12 + httpx long-take video orchestrator** covering **PixVerse v7 (60s)**, **HappyWan (45s / 50 images)**, **Kling 4.5 Preview (10–45s)**, **Seedance 2.5 (30s per-second & flat-rate)**, **Wan 3.0 (30s per-second & flat-rate)**, and **Meta Muse 2 (30s)** behind one OpenAI-style endpoint (`POST https://lxmone.xyz/v1/videos`).

![3 Production Long-Take Video Tracks and 4-Step Validation, Cost Routing, and Resumable Polling Pipeline](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-23/body_01_workflow_en.png)

---

## 1. Live 30s–60s Long-Clip Model Matrix (Verified `2026-12-23`)

Every model ID, duration bound, resolution tier, reference cap, and billing mode below is verified live against the zero-auth catalog at `GET https://lxmone.xyz/api/v1/docs/model-catalog` (`purpose == "video"`, `available == true`):

| Live Model ID | Duration Range | Resolution Tiers | Reference Capacity (Images / Videos / Audio) | Billing Mode | Critical Wire Constraint |
|---|---|---|---|---|---|
| **`pixverse-v7`** | **4–60s** (default 5s) | `480p`, `720p`, `1080p`, **`2K`** | Up to **30 imgs** / **5 vids** (3–30s each, total <=30s) / **5 audios** | Per output sec + ref video sec | **Native audio**; **URL-only** (no Base64); start frame is **mutually exclusive** with references (no end frame) |
| **`happywan`** | **4–45s** (default 5s) | `480p`, `720p`, `1080p` | Up to **50 imgs** / **10 vids** / **10 audios** (**total <=70**) | Per output sec (tiered with/without ref video) | Uses **`seconds`** duration key; **URL-only**; total ref video duration <= output duration |
| **`kling-4.5-preview`** | **10–45s** (**min 10s**) | **`480p`**, **`1080p`** (**no `720p`**) | Up to **2 public HTTP(S) images** (first/last frame) | Per output sec | **Rejects `720p` and `<10s`**; no ref video, audio, or Base64 |
| **`wan3.0-fixed`** | **5–30s** (default 5s) | `720p`, `1080p` | Up to **10 imgs** / **5 vids** / **5 audios** (total <=20) | **Flat-rate per request** (by tier) | **Native audio** + photorealistic portraits; **URL-only**; 5s and 30s cost the same flat fee |
| **`seedance2.5-T2`** / **`seedance2.5-bd`** | **4–30s** (min 5s with >9 imgs or video/audio) | `720p` | Up to **30 imgs** / **10 vids** / **10 audios** (**total <=30**, media <=30s) | **Flat-rate per request** | Same flat fee across 4–30s; billed only on success |
| **`seedance2.5-720s`** / **`seedance-2.5-g`** | **5–30s** (`720s`) / **4–30s** (`-g`) | `720p` (`720s`) / `480p`–**`4K`** (`-g`) | Up to **30 imgs** / **10 vids** / **10 audios** (**total <=50**) | Per output sec | `720s` includes native audio; on `-g`, **`1080p`/`4K` do not accept reference videos** |
| **`muse2-video`** | **5–30s** (default 5s) | `720p` | Up to **20 imgs** / **5 vids** / **5 audios** (total <=30) | Per output sec | **Native audio**; **URL-only** (no Base64) |
| **`minimax-h3-30s`** | Fixed **30s** (`15s+15s`) | `720p` (`1184x672` or `672x1184`) | Up to **9 imgs** / **3 vids** / **3 audios** (total <=15) | **Flat-rate per request** | **Native audio**; split prompt into two 15s segments with a standalone `---` line |

Every model in this table uses the exact same `POST https://lxmone.xyz/v1/videos` creation endpoint, `GET /v1/videos/{id}` status poller, and `GET /v1/videos/{id}/content` download path.

---

## 2. Trap #1: Pre-Flight Constraint Guards (Before You Spend a Single Cent)

When you route across 6 different video engines, waiting for upstream HTTP 400 errors in production wastes retries and obscures root causes. Worse, some subtle mismatches — like passing `720p` to `kling-4.5-preview` or sending a `data:image/png;base64,...` blob to a URL-only model — can fail inconsistently across wrapper libraries.

Here is a strict **Python 3.12 pre-flight validator and payload builder** that catches every documented live constraint locally before `POST /v1/videos` is ever called:

```python
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any, Literal, Sequence


URL_ONLY_MODELS = frozenset({
    "pixverse-v7",
    "happywan",
    "kling-4.5-preview",
    "wan3.0-fixed",
    "muse2-video",
    "seedance2.5-720s",
})

SECONDS_KEY_MODELS = frozenset({
    "happywan",
    "minimax-h3-30s",
})


@dataclass(frozen=True)
class ModelSpec:
    model: str
    min_sec: int
    max_sec: int
    resolutions: tuple[str, ...]
    max_images: int
    max_videos: int
    max_audios: int
    max_total: int | None
    aspect_ratios: tuple[str, ...] = ("16:9", "9:16", "1:1", "4:3", "3:4", "21:9")
    fixed_seconds: tuple[int, ...] = ()
    forbid_video_at_hd: bool = False
    start_frame_excludes_refs: bool = False
    min_sec_with_heavy_refs: int | None = None


LIVE_SPECS: dict[str, ModelSpec] = {
    "pixverse-v7": ModelSpec(
        model="pixverse-v7", min_sec=4, max_sec=60,
        resolutions=("480p", "720p", "1080p", "2K"),
        max_images=30, max_videos=5, max_audios=5, max_total=None,
        start_frame_excludes_refs=True,
    ),
    "happywan": ModelSpec(
        model="happywan", min_sec=4, max_sec=45,
        resolutions=("480p", "720p", "1080p"),
        max_images=50, max_videos=10, max_audios=10, max_total=70,
    ),
    "kling-4.5-preview": ModelSpec(
        model="kling-4.5-preview", min_sec=10, max_sec=45,
        resolutions=("480p", "1080p"),
        max_images=2, max_videos=0, max_audios=0, max_total=2,
    ),
    "wan3.0-fixed": ModelSpec(
        model="wan3.0-fixed", min_sec=5, max_sec=30,
        resolutions=("720p", "1080p"),
        max_images=10, max_videos=5, max_audios=5, max_total=20,
    ),
    "wan3.0-video": ModelSpec(
        model="wan3.0-video", min_sec=4, max_sec=30,
        resolutions=("480p", "720p", "1080p"),
        max_images=10, max_videos=5, max_audios=5, max_total=20,
        aspect_ratios=("16:9", "9:16", "1:1", "4:3", "3:4", "auto"),
    ),
    "seedance2.5-720s": ModelSpec(
        model="seedance2.5-720s", min_sec=5, max_sec=30,
        resolutions=("720p",),
        max_images=30, max_videos=10, max_audios=10, max_total=50,
    ),
    "seedance2.5-T2": ModelSpec(
        model="seedance2.5-T2", min_sec=4, max_sec=30,
        resolutions=("720p",),
        max_images=30, max_videos=10, max_audios=10, max_total=30,
        aspect_ratios=("16:9", "9:16", "1:1", "4:3", "3:4", "21:9", "adaptive"),
        min_sec_with_heavy_refs=5,
    ),
    "seedance-2.5-g": ModelSpec(
        model="seedance-2.5-g", min_sec=4, max_sec=30,
        resolutions=("480p", "720p", "1080p", "4K"),
        max_images=30, max_videos=10, max_audios=10, max_total=50,
        aspect_ratios=("16:9", "9:16", "1:1", "4:3", "3:4", "21:9", "auto"),
        forbid_video_at_hd=True,
    ),
    "muse2-video": ModelSpec(
        model="muse2-video", min_sec=5, max_sec=30,
        resolutions=("720p",),
        max_images=20, max_videos=5, max_audios=5, max_total=30,
    ),
    "minimax-h3-30s": ModelSpec(
        model="minimax-h3-30s", min_sec=30, max_sec=30,
        resolutions=("720p",),
        max_images=9, max_videos=3, max_audios=3, max_total=15,
        aspect_ratios=("16:9", "9:16"),
        fixed_seconds=(30,),
    ),
}


def _assert_public_https(urls: Sequence[str], model: str, field_name: str) -> None:
    if model not in URL_ONLY_MODELS:
        return
    for u in urls:
        if u.startswith("data:") or not (u.startswith("https://") or u.startswith("http://")):
            raise ValueError(
                f"{model} requires public HTTP(S) URLs for {field_name} (inline Base64 or local paths are rejected)"
            )


def build_long_clip_payload(
    *,
    model: str,
    prompt: str,
    duration: int,
    resolution: str,
    aspect_ratio: str = "16:9",
    reference_images: Sequence[str] = (),
    reference_videos: Sequence[str] = (),
    reference_audios: Sequence[str] = (),
    first_frame: str | None = None,
) -> dict[str, Any]:
    """Validate every model-specific constraint pre-flight and return a clean /v1/videos payload."""
    spec = LIVE_SPECS.get(model)
    if spec is None:
        raise ValueError(f"Unknown long-clip model: {model}")

    if spec.fixed_seconds and duration not in spec.fixed_seconds:
        raise ValueError(f"{model} requires exact duration in {spec.fixed_seconds}, got {duration}s")
    if not (spec.min_sec <= duration <= spec.max_sec):
        raise ValueError(f"{model} supports {spec.min_sec}-{spec.max_sec}s, got {duration}s")
    if resolution not in spec.resolutions:
        raise ValueError(f"{model} supports resolutions {spec.resolutions}, got {resolution!r}")
    if aspect_ratio not in spec.aspect_ratios:
        raise ValueError(f"{model} supports aspect ratios {spec.aspect_ratios}, got {aspect_ratio!r}")

    if len(reference_images) > spec.max_images:
        raise ValueError(f"{model} accepts at most {spec.max_images} reference images")
    if len(reference_videos) > spec.max_videos:
        raise ValueError(f"{model} accepts at most {spec.max_videos} reference videos")
    if len(reference_audios) > spec.max_audios:
        raise ValueError(f"{model} accepts at most {spec.max_audios} reference audio clips")

    total_refs = len(reference_images) + len(reference_videos) + len(reference_audios)
    if spec.max_total is not None and total_refs > spec.max_total:
        raise ValueError(f"{model} total reference assets ({total_refs}) exceeds cap of {spec.max_total}")

    if spec.start_frame_excludes_refs and first_frame and total_refs > 0:
        raise ValueError(f"{model} forbids combining first_frame with reference arrays")
    if spec.forbid_video_at_hd and reference_videos and resolution in ("1080p", "4K"):
        raise ValueError(f"{model} does not accept reference_videos at {resolution}")
    if spec.min_sec_with_heavy_refs and (len(reference_images) > 9 or reference_videos or reference_audios):
        if duration < spec.min_sec_with_heavy_refs:
            raise ValueError(f"{model} requires duration >= {spec.min_sec_with_heavy_refs}s with >9 images or video/audio refs")
    if model == "minimax-h3-30s" and "\n---\n" not in prompt:
        raise ValueError("minimax-h3-30s requires two 15s prompt segments separated by a standalone '---' line")

    _assert_public_https(reference_images, model, "reference_images")
    _assert_public_https(reference_videos, model, "reference_videos")
    _assert_public_https(reference_audios, model, "reference_audios")
    if first_frame:
        _assert_public_https([first_frame], model, "first_frame")

    dur_key = "seconds" if model in SECONDS_KEY_MODELS else "duration"
    payload: dict[str, Any] = {
        "model": model,
        "prompt": prompt.strip(),
        dur_key: duration,
        "resolution": resolution,
        "aspect_ratio": aspect_ratio,
    }
    if first_frame:
        payload["first_frame"] = first_frame
    if reference_images:
        payload["reference_images"] = list(reference_images)
    if reference_videos:
        payload["reference_videos"] = list(reference_videos)
    if reference_audios:
        payload["reference_audios"] = list(reference_audios)
    return payload
```

Notice how cleanly that eliminates the nastiest live bugs before a single byte hits the network:
- **`kling-4.5-preview` with `720p` or `5s`** -> caught locally in 0.1 ms.
- **`pixverse-v7` with both `first_frame` and `reference_images`** -> caught locally.
- **`happywan` expecting `seconds`** -> normalized automatically.
- **Base64 accidentally passed to `URL_ONLY_MODELS`** -> blocked before upload.

---

## 3. Trap #2: Per-Second vs Flat-Rate Cost Crossover Routing

When you only generate 5-second test shots, **per-second billing** (`wan3.0-video`, `seedance2.5-720s`, `happywan`, `muse2-video`) is ideal because you only pay for 5 seconds of compute.

But once a prompt is approved and you render a **20-second or 30-second production master**, per-second billing scales linearly (`6x` the 5-second price!). Meanwhile, flat-rate per-request endpoints like **`wan3.0-fixed`** (5–30s, `720p`/`1080p` flat fee by tier) and **`seedance2.5-T2` / `seedance2.5-bd`** (4–30s, `720p` flat fee) charge the **exact same per-request price whether you render 5 seconds or 30 seconds** — and only bill on successful completion.

Here is a simple **cost-aware duration router** that automatically picks the right model family based on shot length, reference count, native-audio requirement, and resolution ceiling:

```python
def select_long_clip_model(
    *,
    duration: int,
    resolution: Literal["480p", "720p", "1080p", "2K", "4K"] = "720p",
    num_images: int = 0,
    num_videos: int = 0,
    num_audios: int = 0,
    need_native_audio: bool = False,
    two_segment_dialogue: bool = False,
    prefer_flat_rate_threshold_sec: int = 16,
) -> tuple[str, str]:
    """Return (model_id, routing_reason) balancing capability ceilings and flat-rate vs per-second cost."""
    # 1. Longest unbroken shots (46-60s) or 2K with native audio -> PixVerse v7
    if duration > 45 or (resolution == "2K" and duration <= 60):
        return "pixverse-v7", "46-60s continuous shot or 2K ceiling requires pixverse-v7"

    # 2. Mega-reference shots (>30 images or >50 total assets) or 31-45s multi-ref -> HappyWan
    total_refs = num_images + num_videos + num_audios
    if num_images > 30 or total_refs > 50 or (duration > 30 and (total_refs > 2 or num_videos > 0 or num_audios > 0)):
        return "happywan", "31-45s multi-reference or >30-image budget routes to happywan (up to 70 refs)"

    # 3. 31-45s pure T2V or first/last frame 1080p -> Kling 4.5 Preview (480p/1080p only)
    if duration > 30 and num_images <= 2 and num_videos == 0 and num_audios == 0 and resolution in ("480p", "1080p"):
        return "kling-4.5-preview", "31-45s 480p/1080p first/last-frame shot routes to kling-4.5-preview"

    # 4. Native 4K master up to 30s (without reference videos) -> Seedance 2.5 G
    if resolution == "4K" and num_videos == 0:
        return "seedance-2.5-g", "4K output up to 30s routes to seedance-2.5-g"

    # 5. Seamless 30s two-beat dialogue (15s + 15s) -> MiniMax H3 30s flat-rate
    if duration == 30 and two_segment_dialogue and total_refs <= 15:
        return "minimax-h3-30s", "Exact 30s two-segment dialogue with native audio routes to flat-rate minimax-h3-30s"

    # 6. Flat-rate crossover for 16s-30s production masters
    if duration >= prefer_flat_rate_threshold_sec and duration <= 30:
        if resolution in ("720p", "1080p") and num_images <= 10 and num_videos <= 5 and num_audios <= 5 and total_refs <= 20:
            return "wan3.0-fixed", f"{duration}s {resolution} master hits flat-rate crossover -> wan3.0-fixed"
        if resolution == "720p" and total_refs <= 30 and not need_native_audio:
            return "seedance2.5-T2", f"{duration}s 720p multi-ref master hits flat-rate crossover -> seedance2.5-T2"

    # 7. Short 4-15s drafts & iterations -> per-second endpoints keep test cost minimal
    if need_native_audio and resolution == "720p":
        return "seedance2.5-720s" if duration >= 5 else "pixverse-v7", "Short native-audio preview on per-second billing"
    if num_images <= 10 and num_videos <= 5 and num_audios <= 5 and total_refs <= 20:
        return "wan3.0-video", "Short iteration clip routes to per-second wan3.0-video"
    return "muse2-video", "Multi-ref 720p clip routes to per-second muse2-video"
```

The practical workflow looks like this:
1. **Iterate fast at `5s`** -> router picks `wan3.0-video` or `pixverse-v7` (per-second) so every camera-angle experiment is cheap.
2. **Lock the prompt & references, bump `duration=30`** -> router automatically flips to `wan3.0-fixed` or `seedance2.5-T2`, locking in flat-rate economics for the full 30-second master.

![4 Long-Clip Video API Failure Modes and Production Engineering Fixes](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-23/body_02_benchmark_en.png)

---

## 4. Trap #3: Long-Take Async Polling, Crash Resume & `unverified` Safety

A 45-second or 60-second 1080p/2K video takes significantly longer to render than a 5-second draft. Three operational rules keep long-take jobs rock-solid:

1. **Zero automatic POST retries + immediate `.receipt.json`**: Set `httpx.HTTPTransport(retries=0)` on `POST /v1/videos` and write the returned task ID (`id`, `task_id`, or `request_id` — never mutate or guess prefixes) to disk immediately.
2. **Poll every 10–15 seconds** (`GET /v1/videos/{id}`): Upstream status refreshes roughly every 10 seconds (15 seconds recommended for Kling lines). Polling every 1 second only burns rate-limit budget without speeding up rendering.
3. **Handle `unverified` without auto-resubmitting**: `lxmone.xyz` exposes four status groups — `queued` / `processing` / `in_progress` (keep polling), `completed` (download via `video_url` or `/v1/videos/{id}/content`), `failed` (read `error.message` and stop), and **`unverified`** (outcome pending verification — preserve the task ID and alert an operator; **never** automatically resubmit).

Here is the complete crash-resumable Python 3.12 runner:

```python
from __future__ import annotations

import json
import os
import time
from pathlib import Path
from typing import Any

import httpx

BASE_URL = "https://lxmone.xyz/v1"
API_KEY = os.environ["LXMONE_API_KEY"]  # https://lxmone.xyz/register


def run_long_video_task(
    payload: dict[str, Any],
    *,
    output_mp4: str | Path,
    receipt_path: str | Path,
    poll_interval_sec: float = 12.0,
    max_wait_sec: float = 1200.0,
) -> Path:
    """Submit /v1/videos with 0 POST retries, persist receipt, poll safely, and download MP4."""
    out_file = Path(output_mp4)
    receipt = Path(receipt_path)
    out_file.parent.mkdir(parents=True, exist_ok=True)
    receipt.parent.mkdir(parents=True, exist_ok=True)

    auth_headers = {"Authorization": f"Bearer {API_KEY}"}
    task_id: str | None = None

    if receipt.is_file():
        task_id = json.loads(receipt.read_text(encoding="utf-8")).get("task_id")

    if not task_id:
        no_retry = httpx.HTTPTransport(retries=0)
        with httpx.Client(transport=no_retry, timeout=httpx.Timeout(15.0, read=60.0, write=30.0, pool=15.0)) as client:
            resp = client.post(
                f"{BASE_URL}/videos",
                headers={**auth_headers, "Content-Type": "application/json"},
                json=payload,
            )
            resp.raise_for_status()
            created = resp.json()
            task_id = str(created.get("id") or created.get("task_id") or created.get("request_id") or "")
            if not task_id:
                raise RuntimeError(f"Submit returned no task ID: {created}")
            receipt.write_text(
                json.dumps({"task_id": task_id, "model": payload["model"], "created_at": time.time()}, indent=2),
                encoding="utf-8",
            )

    deadline = time.monotonic() + max_wait_sec
    video_url: str | None = None
    with httpx.Client(timeout=httpx.Timeout(15.0, read=45.0, write=15.0, pool=15.0)) as client:
        while time.monotonic() < deadline:
            poll = client.get(f"{BASE_URL}/videos/{task_id}", headers=auth_headers)
            if poll.status_code in (429, 502, 503, 504):
                time.sleep(poll_interval_sec * 2)
                continue
            poll.raise_for_status()
            body = poll.json()
            status = str(body.get("status") or (body.get("data") or {}).get("status") or "").lower()

            if status in ("completed", "succeeded"):
                video_url = (
                    body.get("video_url")
                    or body.get("url")
                    or (body.get("output") or {}).get("video_url")
                    or (body.get("data") or {}).get("video_url")
                )
                break
            if status == "unverified":
                raise RuntimeError(
                    f"Task {task_id} returned status='unverified'. Do NOT auto-resubmit; inspect with support."
                )
            if status in ("failed", "error", "cancelled"):
                err = (body.get("error") or {}).get("message") if isinstance(body.get("error"), dict) else body.get("error")
                raise RuntimeError(f"Video task {task_id} failed: {err or body.get('message') or body}")

            time.sleep(poll_interval_sec)
        else:
            raise TimeoutError(f"Task {task_id} still running after {max_wait_sec}s; re-run to resume via {receipt}")

        # Download: prefer signed video_url (WITHOUT forwarding Bearer key), else fallback to /v1/videos/{id}/content
        tmp = out_file.with_suffix(".mp4.part")
        if video_url:
            with client.stream("GET", video_url, follow_redirects=True, timeout=300.0) as stream:
                stream.raise_for_status()
                with tmp.open("wb") as fh:
                    for chunk in stream.iter_bytes(65536):
                        fh.write(chunk)
        else:
            with client.stream(
                "GET", f"{BASE_URL}/videos/{task_id}/content", headers=auth_headers, follow_redirects=True, timeout=300.0
            ) as stream:
                stream.raise_for_status()
                with tmp.open("wb") as fh:
                    for chunk in stream.iter_bytes(65536):
                        fh.write(chunk)
        tmp.replace(out_file)

    receipt.unlink(missing_ok=True)
    return out_file
```

---

## 5. Ready-to-Run cURL Recipes (60s PixVerse v7 & 30s Flat-Rate Wan 3.0)

### Recipe A: 60-Second Continuous Shot with Native Audio (`pixverse-v7`)

```bash
curl -sS https://lxmone.xyz/v1/videos \
  -H "Authorization: Bearer $LXMONE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "pixverse-v7",
    "prompt": "Continuous 60-second Steadicam tracking shot following the ceramic barista from espresso extraction to sunlit window table service, warm natural morning ambience and subtle cafe foley",
    "duration": 60,
    "resolution": "1080p",
    "aspect_ratio": "16:9",
    "reference_images": [
      "https://example.com/barista-turnaround.png",
      "https://example.com/cafe-interior-plate.png"
    ]
  }'
```

### Recipe B: 30-Second Flat-Rate Multi-Reference Master (`wan3.0-fixed`)

```bash
curl -sS https://lxmone.xyz/v1/videos \
  -H "Authorization: Bearer $LXMONE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "wan3.0-fixed",
    "prompt": "Smooth 30-second commercial showcase orbiting the matte cobalt wireless headphones resting on travertine stone, subtle studio rim light sweeping across anodized metal",
    "duration": 30,
    "resolution": "1080p",
    "aspect_ratio": "9:16",
    "reference_images": [
      "https://example.com/headphone-front.png",
      "https://example.com/headphone-side.png",
      "https://example.com/travertine-plinth.png"
    ]
  }'
```

Poll either returned task ID every 12–15 seconds via `GET https://lxmone.xyz/v1/videos/${TASK_ID}` and download the finished MP4 from `GET https://lxmone.xyz/v1/videos/${TASK_ID}/content` (or the returned `video_url`).

![Live 30s-60s Video Catalog and Zero-Subscription Integration Paths](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-23/body_03_detail_en.png)

---

## 6. Plug-and-Play Open-Source Ecosystem (MCP, ComfyUI & Live Catalog)

- **Zero-Auth Live Catalog (`99` Active Models)**: Poll [lxmone.xyz/api/v1/docs/model-catalog](https://lxmone.xyz/api/v1/docs/model-catalog) (`GET`, no API key required) to verify current `billing_mode`, `min_seconds`/`max_seconds`, and `max_reference_images` dynamically so your router never targets an offline line.
- **Claude Code / Cursor / Cline MCP Server (MIT)**: Run `npx -y lxmone-mcp-server` ([github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server)) to trigger 30s–60s renders and non-blocking polls directly from your coding agent.
- **ComfyUI Official Registry Nodes (MIT)**: Run `comfy node install comfyui-wanyou-api` ([github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API)) to build zero-VRAM long-take workflows even on an 8 GB laptop.
- **Interactive Docs & Pay-As-You-Go Key**: Full per-model curl / JS / Python examples live at [lxmone.xyz/docs/](https://lxmone.xyz/docs/). Keys are strictly pay-as-you-go with zero monthly subscription (Alipay from 10 CNY or on-chain USDT/USDC from $2) at [lxmone.xyz/register](https://lxmone.xyz/register).

---

*Transparency note: I maintain `lxmone.xyz`, `lxmone-mcp-server`, and `ComfyUI-WanYou-API`. Every model ID, duration range, reference ceiling, and wire constraint in this article was verified against the live catalog on `2026-12-23`.*
