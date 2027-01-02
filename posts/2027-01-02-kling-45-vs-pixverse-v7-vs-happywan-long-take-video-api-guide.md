# Long-Take AI Video Engineering (10s-60s): Kling 4.5 Preview vs PixVerse V7 vs HappyWan — Per-Second USD Pricing, Reference-Cap Traps & a Pre-Flight Validator

Stitching twelve 5-second AI video clips into a 60-second sequence breaks down quickly in production: every cut forces re-sampling of lighting, facial geometry, wardrobe texture, and camera inertia, compounding drift even with last-frame chaining.

Native 10s–60s long-take models fix continuity, yet introduce two API failure modes: **instant HTTP 400 rejections** and **silent multi-dollar overruns**. Attaching 30s of reference video to a 60s 2K render adds `$4.5000` on an additive-billing model. Sending a `5s` draft or `720p` preview to another fails outright because it enforces a `10s` floor and exposes no `720p` tier.

> Disclosure: I maintain [lxmone.xyz](https://lxmone.xyz/pricing). Every capability flag, duration bound, resolution tier, reference cap, and 4-decimal USD rate below was verified against `GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en` on 2027-01-02 (`generated_at: 2027-01-02T12:47:59+08:00`, 201 total models: 99 live `available: true`, 102 paused).

Below are the live 2027-01-02 contracts for **`kling-4.5-preview`**, **`pixverse-v7`**, and **`happywan`** plus companion live lines (`happywan-prime`, `wan3.0-video-s`, `wan3.0-video`, `seedance-2.6-flash`, `seedance-2.6-g`), the reference-video pricing crossover math, and a runnable Python 3.10+ pre-flight validator.

---

## 1. Five Live Long-Take Contract Traps That Break Naive Wrappers

All three core long-take models use the same async OpenAI-style video protocol (`POST /v1/videos`, `billing_mode: video_per_second`), yet their runtime schemas diverge sharply.

![Long-Take Video Routing (10s-60s): 3 Live Official-Relay Tracks and 4-Stage Pre-Flight Pipeline](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2027-01-02/body_01_workflow_en.png)

| Contract Field | `kling-4.5-preview` ([API](https://lxmone.xyz/models/kling-4-5-api)) | `pixverse-v7` ([API](https://lxmone.xyz/models/pixverse-v7-api)) | `happywan` ([API](https://lxmone.xyz/models/happywan-api)) |
| --- | --- | --- | --- |
| **Duration (int)** | `10-45s` (def `10s`) | `4-60s` (def `5s`) | `4-45s` (def `5s`) |
| **Resolutions** | `480p` (def), `1080p` (**no 720p**) | `480p`, `720p` (def), `1080p`, `2K` | `480p`, `720p` (def), `1080p` |
| **Aspect Ratios** | `1:1/16:9/9:16/4:3/3:4/21:9` | `16:9/9:16/4:3/3:4/1:1/21:9` | `16:9/9:16/1:1/4:3/3:4/21:9` |
| **Native Audio** | No (`false`) | **Yes (`true`)** | No (`false`) |
| **Ref Caps** | `2` imgs max (`0` vid/aud, **no Base64**) | `30` imgs, `5` vids (`3-30s`, `<=30s`), `5` aud (`40` total); start frame mutex | `50` imgs, `10` vids (`<=output_s`), `10` aud (`70` total) |
| **Ref-Video Billing** | Output sec only | **Additive**: `(out_s + ref_s) * rate` | **Tier surcharge**: `+31.88%` (720p) / `+35.41%` (1080p) |

Five recurring traps break production pipelines across these schemas:

1. **`kling-4.5-preview` 10s floor & missing `720p`**: Defaulting to `5s` drafts or `720p` fails immediately—duration must be `10..45` integer seconds, and resolution must be `480p` or `1080p`.
2. **Base64 and media leakage on `kling-4.5-preview`**: Max 2 public HTTP(S) image URLs for first/last frame control; inline `data:` Base64 strings, a third image, or any reference video/audio return HTTP 400.
3. **`pixverse-v7` start-frame mutex & schema-vs-doc cap**: A start frame is **mutually exclusive** with reference assets (public HTTPS URLs). Also, `capabilities.max_reference_videos` lists `7` while `description_en` restricts requests to `5` reference videos (`3-30s` each, total `<=30s`)—enforce the stricter `<=5` and `<=30s` limits pre-flight.
4. **`happywan` reference-duration ceiling**: Handles up to 70 references (`50` images + `10` videos + `10` audios), but enforces `sum(ref_video_durations) <= output_duration`.
5. **Companion boundaries & live checks**: `wan3.0-video` and `wan3.0-video-s` reject `21:9` (`16:9/9:16/1:1/4:3/3:4/auto` only), `happywan-prime` (`4-45s`) and `wan3.0-video-s` (`4-30s`) set `reference_videos: false`, and `seedance-2.6-g` (`4-30s`) lacks `480p`. Always verify `available: true` dynamically (102 catalog models are paused).

---

## 2. Verified 2027-01-02 Per-Second USD Tables & Ref-Video Crossover

All rates and totals below were computed with Python `decimal.Decimal` from live `available: true` entries on 2027-01-02.

### Standard Output-Second Cost Matrix (`0s` Reference Video)

| Live Model | Tier | Rate/s | 10s | 15s | 30s | 45s | 60s |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `kling-4.5-preview` | `480p` / `1080p` | `$0.0552`/`$0.1214` | `$0.5520`/`$1.2140` | `$0.8280`/`$1.8210` | `$1.6560`/`$3.6420` | `$2.4840`/`$5.4630` | N/A |
| `pixverse-v7` | `480p` / `720p` | `$0.0552`/`$0.0773` | `$0.5520`/`$0.7730` | `$0.8280`/`$1.1595` | `$1.6560`/`$2.3190` | `$2.4840`/`$3.4785` | `$3.3120`/`$4.6380` |
| `pixverse-v7` | `1080p` / `2K` | `$0.1059`/`$0.1500` | `$1.0590`/`$1.5000` | `$1.5885`/`$2.2500` | `$3.1770`/`$4.5000` | `$4.7655`/`$6.7500` | `$6.3540`/`$9.0000` |
| `happywan` | `480p` | `$0.0398` | `$0.3980` | `$0.5970` | `$1.1940` | `$1.7910` | N/A |
| `happywan` | `720p` (`ref`) | `$0.0552`(`$0.0728`) | `$0.5520`(`$0.7280`) | `$0.8280`(`$1.0920`) | `$1.6560`(`$2.1840`) | `$2.4840`(`$3.2760`) | N/A |
| `happywan` | `1080p` (`ref`) | `$0.1059`(`$0.1434`) | `$1.0590`(`$1.4340`) | `$1.5885`(`$2.1510`) | `$3.1770`(`$4.3020`) | `$4.7655`(`$6.4530`) | N/A |
| `happywan-prime` | `480p`/`720p`/`1080p` | `$0.0486`/`$0.0838`/`$0.1500` | `$0.4860`/`$0.8380`/`$1.5000` | `$0.7290`/`$1.2570`/`$2.2500` | `$1.4580`/`$2.5140`/`$4.5000` | `$2.1870`/`$3.7710`/`$6.7500` | N/A |
| `seedance-2.6-flash` | `720p`/`1080p` (`ref`) | `$0.0486`/`$0.0993` (`$0.0552`/`$0.1214`) | `$0.4860`/`$0.9930` (`$0.5520`/`$1.2140`) | `$0.7290`/`$1.4895` (`$0.8280`/`$1.8210`) | `$1.4580`/`$2.9790` (`$1.6560`/`$3.6420`) | N/A | N/A |
| `wan3.0-video-s` | `480p`/`720p`/`1080p` | `$0.0332`/`$0.0552`/`$0.0662` | `$0.3320`/`$0.5520`/`$0.6620` | `$0.4980`/`$0.8280`/`$0.9930` | `$0.9960`/`$1.6560`/`$1.9860` | N/A | N/A |

Companion `<=30s` live lines: `wan3.0-video` (`$0.0332`/`$0.0573`/`$0.0773/s` additive) and [`seedance-2.6-g`](https://lxmone.xyz/models/seedance-2-6-api) (`720p $0.0993/s`, `1080p $0.4302/s`, `4K $0.6618/s`; 10s 4K = `$6.6180`, 30s 4K = `$19.8540`).

### `pixverse-v7` Additive Reference-Video Billing (`(output_s + ref_s) * rate`)

| Input Ref (Cap 30s) | 10s (1080p/2K) | 15s (1080p/2K) | 30s (1080p/2K) | 45s (1080p/2K) | 60s (1080p/2K) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **+5s ref** | `$1.5885`/`$2.2500` | `$2.1180`/`$3.0000` | `$3.7065`/`$5.2500` | `$5.2950`/`$7.5000` | `$6.8835`/`$9.7500` |
| **+15s ref** | `$2.6475`/`$3.7500` | `$3.1770`/`$4.5000` | `$4.7655`/`$6.7500` | `$6.3540`/`$9.0000` | `$7.9425`/`$11.2500` |
| **+30s ref** | `$4.2360`/`$6.0000` | `$4.7655`/`$6.7500` | `$6.3540`/`$9.0000` | `$7.9425`/`$11.2500` | `$9.5310`/`$13.5000` |

*(For `+10s` ref video: 1080p is `$2.1180`/`$2.6475`/`$4.2360`/`$5.8245`/`$7.4130`; 2K is `$3.0000`/`$3.7500`/`$6.0000`/`$8.2500`/`$10.5000`.)*

![Long-Take Parameter Traps and Reference-Billing Failure Matrix](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2027-01-02/body_02_benchmark_en.png)

### The 1080p Ref-Video Pricing Crossover

At `1080p`, both `pixverse-v7` and `happywan` share a `$0.1059/s` base rate, yet diverge once a reference video is attached:
- `happywan` switches to a fixed tier surcharge (`$0.1434/s`, `+35.41%`) regardless of reference clip length.
- `pixverse-v7` keeps `$0.1059/s` but bills `output_s + ref_video_s`.

Setting the two equal gives the exact crossover ratio `ref_video_s / output_s = 0.3541`:
- **15s output** (breakeven `5.31s`): `5s` ref favors `pixverse-v7` (`$2.1180` vs `$2.1510`); `15s` ref favors `happywan` (`$2.1510` vs `$3.1770`).
- **30s output** (breakeven `10.62s`): `5s` ref favors `pixverse-v7` (`$3.7065` vs `$4.3020`); `15s` ref favors `happywan` (`$4.3020` vs `$4.7655`).
- **45s output** (breakeven `15.93s`): `15s` ref still favors `pixverse-v7` (`$6.3540` vs `$6.4530`); `30s` ref favors `happywan` (`$6.4530` vs `$7.9425`).
- **At `720p`**, no crossover exists: `happywan` with ref video (`$0.0728/s`) already undercuts `pixverse-v7`'s `720p` base rate (`$0.0773/s`).

---

## 3. Four Production Multi-Shot Budgets: Routed vs Naive Defaults

Pre-flight routing—drafting at `480p`, stripping unused ref videos, and assigning cutaways to cheaper live lines—cuts spend by **29.02% to 50.71%**. Test custom durations in the [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator).

![Verified 2027-01-02 Long-Take USD Budgets and Model Comparison Matrix](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2027-01-02/body_03_detail_en.png)

| Scenario | Naive Spend | Pre-Flight Routed Breakdown | Routed USD | Savings |
| --- | --- | --- | ---: | --- |
| **1. 60s Hero (3-pass)** | `3x60s 2K` `$27.0000` | `2x60s 480p` (`$6.6240`) + `1x60s 2K` (`$9.0000`) | **`$15.6240`** | **`42.13%`** (`$11.3760`) |
| **2. 120s Ad (`4x30s`)** | 2K `$18.0000` · Kling `$14.5680` | `kling-4.5-preview` (`$3.6420`) + `pixverse-v7` (`$3.1770`) + `happywan 720p` (`$1.6560`) + `wan3.0-video-s` (`$1.9860`) | **`$10.4610`** | **`41.88%`** / **`28.19%`** |
| **3. 180s Drama (`4x45s`)** | 2K `$27.0000` · HW ref `$25.8120` | `kling-4.5-preview` (`$5.4630`) + `happywan 1080p ref` (`$6.4530`) + `happywan 720p` (`$2.4840`) + `pixverse-v7` (`$4.7655`) | **`$19.1655`** | **`29.02%`** / **`25.75%`** |
| **4. 10-Clip Funnel (`30->10x15s`)** | 2K `$67.5000` · Kling `$54.6300` | Screen `20x wan3.0-video-s 480p` (`$9.9600`) + `10x seedance-2.6-flash 720p ref` (`$8.2800`); promote `4x kling-4.5-preview` (`$7.2840`) + `3x pixverse-v7` (`$4.7655`) + `3x wan3.0-video-s` (`$2.9790`) | **`$33.2685`** | **`50.71%`** / **`39.10%`** |

Adding companion plates (`8x seedream-5.5` at `$0.0264/img` = `$0.2112`) and voiceover (`2,000` chars `seed-tts-3.0` at `$0.0662/1K chars` = `$0.1324`) brings Budget 3's 3-minute drama total to **`$19.5091`**. (On Budget 1 targeting `1080p`, 2x 480p drafts + 1x 1080p master drops spend from `$19.0620` to `$12.9780`, saving `31.92%`.)

---

## 4. Runnable Python 3.10+ Pre-Flight Validator & Cost Router

Save as `long_take_router.py` and run `python long_take_router.py`. It uses Python 3.10+ stdlib only, validates duration bounds, resolution tiers, aspect ratios, reference caps, start-frame mutual exclusivity, public URL rules, and USD ceilings before spending, and runs offline self-tests with zero API keys.

```python
from __future__ import annotations

import json
import os
import urllib.request
import uuid
from dataclasses import dataclass, field
from decimal import Decimal, ROUND_HALF_UP
from typing import Dict, List, Optional, Tuple

VIDEOS_URL = "https://lxmone.xyz/v1/videos"
D4 = Decimal("0.0001")
ALL_RATIOS = ("1:1", "16:9", "9:16", "4:3", "3:4", "21:9")
WAN_RATIOS = ("16:9", "9:16", "1:1", "4:3", "3:4", "auto")


class PreflightError(ValueError):
    """Raised when a long-take request violates schema bounds or budget caps."""


@dataclass(frozen=True)
class ModelSpec:
    name: str
    min_s: int
    max_s: int
    rates: Dict[str, Decimal]
    ref_rates: Dict[str, Decimal]
    ratios: Tuple[str, ...]
    audio_out: bool
    caps: Tuple[int, int, int, int]  # (imgs, vids, audios, total)
    billing: str  # "output" | "additive" | "surcharge"
    allow_b64: bool = True
    start_mutex: bool = False
    vid_bounds: Optional[Tuple[int, int, int]] = None  # (min_item, max_item, max_total)
    vid_lte_out: bool = False


def _d(v: str) -> Decimal:
    return Decimal(v)


LIVE_MODELS: Dict[str, ModelSpec] = {
    "kling-4.5-preview": ModelSpec("kling-4.5-preview", 10, 45, {"480p": _d("0.0552"), "1080p": _d("0.1214")}, {}, ALL_RATIOS, False, (2, 0, 0, 2), "output", allow_b64=False),
    "pixverse-v7": ModelSpec("pixverse-v7", 4, 60, {"480p": _d("0.0552"), "720p": _d("0.0773"), "1080p": _d("0.1059"), "2K": _d("0.1500")}, {}, ALL_RATIOS, True, (30, 5, 5, 40), "additive", allow_b64=False, start_mutex=True, vid_bounds=(3, 30, 30)),
    "happywan": ModelSpec("happywan", 4, 45, {"480p": _d("0.0398"), "720p": _d("0.0552"), "1080p": _d("0.1059")}, {"480p": _d("0.0398"), "720p": _d("0.0728"), "1080p": _d("0.1434")}, ALL_RATIOS, False, (50, 10, 10, 70), "surcharge", vid_lte_out=True),
    "happywan-prime": ModelSpec("happywan-prime", 4, 45, {"480p": _d("0.0486"), "720p": _d("0.0838"), "1080p": _d("0.1500")}, {}, ALL_RATIOS, False, (50, 0, 10, 60), "output"),
    "seedance-2.6-flash": ModelSpec("seedance-2.6-flash", 4, 30, {"480p": _d("0.0398"), "720p": _d("0.0486"), "1080p": _d("0.0993")}, {"480p": _d("0.0398"), "720p": _d("0.0552"), "1080p": _d("0.1214")}, ALL_RATIOS, False, (10, 5, 5, 20), "surcharge"),
    "wan3.0-video-s": ModelSpec("wan3.0-video-s", 4, 30, {"480p": _d("0.0332"), "720p": _d("0.0552"), "1080p": _d("0.0662")}, {}, WAN_RATIOS, False, (10, 0, 5, 15), "output"),
}


@dataclass(frozen=True)
class LongTakeRequest:
    model: str
    prompt: str
    duration: int
    resolution: str
    aspect_ratio: str = "16:9"
    max_usd: Optional[Decimal] = None
    require_audio: bool = False
    start_frame_url: Optional[str] = None
    ref_images: List[str] = field(default_factory=list)
    ref_video_secs: List[int] = field(default_factory=list)
    ref_audio_count: int = 0


def _check_url(url: str, label: str, allow_b64: bool) -> None:
    if url.startswith("data:"):
        if not allow_b64:
            raise PreflightError(f"{label} rejects Base64; use HTTP(S).")
    elif not url.startswith(("https://", "http://")):
        raise PreflightError(f"{label} must be HTTP(S): {url!r}")


def validate_and_quote(req: LongTakeRequest) -> Decimal:
    spec = LIVE_MODELS.get(req.model)
    if spec is None:
        raise PreflightError(f"Non-live model: {req.model!r}")
    if type(req.duration) is not int or not (spec.min_s <= req.duration <= spec.max_s):
        raise PreflightError(f"{spec.name} requires {spec.min_s}-{spec.max_s}s; got {req.duration!r}.")
    if req.resolution not in spec.rates:
        raise PreflightError(f"{spec.name} lacks {req.resolution!r}; valid: {sorted(spec.rates)}.")
    if req.aspect_ratio not in spec.ratios:
        raise PreflightError(f"{spec.name} rejects {req.aspect_ratio!r}.")
    if req.require_audio and not spec.audio_out:
        raise PreflightError(f"{spec.name} has no native audio.")

    for label, url in ([("start_frame", req.start_frame_url)] if req.start_frame_url else []) + [
        (f"ref_images[{i}]", u) for i, u in enumerate(req.ref_images)
    ]:
        _check_url(url, f"{spec.name}.{label}", spec.allow_b64)

    n_img, n_vid, n_aud = len(req.ref_images), len(req.ref_video_secs), req.ref_audio_count
    tot = n_img + n_vid + n_aud
    if spec.start_mutex and req.start_frame_url and tot:
        raise PreflightError(f"{spec.name} forbids mixing start_frame_url and references.")
    if any(a > b for a, b in zip((n_img, n_vid, n_aud, tot), spec.caps)):
        raise PreflightError(f"{spec.name} ref cap exceeded: {(n_img, n_vid, n_aud, tot)} > {spec.caps}.")

    ref_sum = sum(req.ref_video_secs)
    if n_vid:
        if any(s <= 0 for s in req.ref_video_secs):
            raise PreflightError("Reference video durations must be >0s.")
        if spec.vid_bounds:
            lo, hi, max_sum = spec.vid_bounds
            if any(not (lo <= s <= hi) for s in req.ref_video_secs) or ref_sum > max_sum:
                raise PreflightError(f"{spec.name} ref videos: {lo}-{hi}s each, total <={max_sum}s.")
        if spec.vid_lte_out and ref_sum > req.duration:
            raise PreflightError(f"{spec.name} requires ref video ({ref_sum}s) <= output ({req.duration}s).")

    bill_s = req.duration + ref_sum if spec.billing == "additive" else req.duration
    rate = spec.ref_rates[req.resolution] if (spec.billing == "surcharge" and n_vid) else spec.rates[req.resolution]
    total = (Decimal(bill_s) * rate).quantize(D4, ROUND_HALF_UP)
    if req.max_usd is not None and total > req.max_usd:
        raise PreflightError(f"Blocked {spec.name}: ${total:.4f} > cap ${req.max_usd:.4f}.")
    return total


def route_cheapest(req: LongTakeRequest, candidates: Tuple[str, ...] = ("kling-4.5-preview", "pixverse-v7", "happywan", "wan3.0-video-s")) -> Tuple[str, Decimal]:
    valid = []
    for name in candidates:
        try:
            valid.append((validate_and_quote(LongTakeRequest(**{**req.__dict__, "model": name})), name))
        except PreflightError:
            continue
    if not valid:
        raise PreflightError("No live model satisfied all constraints.")
    cost, model = min(valid)
    return model, cost


def submit_video(req: LongTakeRequest) -> dict:
    quote = validate_and_quote(req)
    api_key = os.environ.get("LXMONE_API_KEY", "").strip()
    if not api_key:
        raise RuntimeError("Set LXMONE_API_KEY before submitting.")
    body = json.dumps({"model": req.model, "prompt": req.prompt, "seconds": req.duration, "resolution": req.resolution, "aspect_ratio": req.aspect_ratio}).encode()
    http_req = urllib.request.Request(VIDEOS_URL, data=body, method="POST", headers={"Authorization": f"Bearer {api_key}", "Content-Type": "application/json", "Idempotency-Key": f"lt-{uuid.uuid4()}"})
    with urllib.request.urlopen(http_req, timeout=90) as resp:  # Single-attempt POST
        return {**json.loads(resp.read().decode()), "preflight_quote_usd": f"{quote:.4f}"}


def run_self_tests() -> None:
    assert validate_and_quote(LongTakeRequest("kling-4.5-preview", "dolly", 30, "1080p")) == _d("3.6420")
    assert validate_and_quote(LongTakeRequest("pixverse-v7", "hero", 60, "2K", ref_video_secs=[30])) == _d("13.5000")
    assert validate_and_quote(LongTakeRequest("happywan", "motion", 45, "1080p", ref_video_secs=[15])) == _d("6.4530")
    assert route_cheapest(LongTakeRequest("", "s", 30, "1080p", ref_video_secs=[5]), ("pixverse-v7", "happywan")) == ("pixverse-v7", _d("3.7065"))
    assert route_cheapest(LongTakeRequest("", "s", 30, "1080p", ref_video_secs=[15]), ("pixverse-v7", "happywan")) == ("happywan", _d("4.3020"))
    for bad in (
        LongTakeRequest("kling-4.5-preview", "s", 5, "1080p"),
        LongTakeRequest("kling-4.5-preview", "s", 10, "720p"),
        LongTakeRequest("kling-4.5-preview", "s", 10, "1080p", ref_images=["data:image/png;base64,AA=="]),
        LongTakeRequest("pixverse-v7", "s", 15, "1080p", start_frame_url="https://example.com/a.jpg", ref_images=["https://example.com/b.jpg"]),
        LongTakeRequest("wan3.0-video-s", "s", 15, "1080p", aspect_ratio="21:9"),
        LongTakeRequest("pixverse-v7", "s", 60, "2K", max_usd=_d("5.0000")),
    ):
        try:
            validate_and_quote(bad)
            raise AssertionError(f"Should fail: {bad}")
        except PreflightError:
            pass
    best_model, best_usd = route_cheapest(LongTakeRequest("", "hero", 60, "2K", require_audio=True))
    print(f"All self-tests passed. 60s 2K native-audio route -> {best_model} @ ${best_usd:.4f}")


if __name__ == "__main__":
    run_self_tests()
```

---

## 5. Honest Trade-Offs: Direct Platforms vs Unified Gateway

- **Use `fal.ai`** when your stack relies on Western GPU regions, corporate card invoicing, or Flux/LoRA fine-tuning pipelines.
- **Use `Replicate`** when deploying custom Cog Docker containers or private open-weight checkpoints.
- **Use `Runway` directly** if your creative team prefers Runway's browser studio, motion brush, director-mode controls, and enterprise seat SLAs over headless API routing.
- **Use [lxmone.xyz](https://lxmone.xyz/pricing)** when you want one OpenAI-compatible `/v1/videos` endpoint spanning live `kling-4.5-preview`, `pixverse-v7`, `happywan`, `happywan-prime`, `wan3.0-video-s`, `seedance-2.6-flash`, and `seedance-2.6-g`—with zero-auth live USD catalog discovery, pay-as-you-go on-chain USDT/USDC from `$2`, no mainland KYC, credits that never expire, and automatic refunds on failed jobs.

---

## Verified Reference Links

- **Live Model Pages**: [Kling 4.5 API](https://lxmone.xyz/models/kling-4-5-api) · [PixVerse V7 API](https://lxmone.xyz/models/pixverse-v7-api) · [HappyWan API](https://lxmone.xyz/models/happywan-api) · [Seedance 2.6 API](https://lxmone.xyz/models/seedance-2-6-api)
- **Live Pricing & Tools**: [lxmone.xyz/pricing](https://lxmone.xyz/pricing) · [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator) · [Live JSON Model Catalog](https://lxmone.xyz/api/v1/docs/model-catalog?lang=en)
