> **Disclosure:** I maintain [lxmone.xyz](https://lxmone.xyz/models/seedance-2-6-api) and its MIT-licensed MCP, ComfyUI, and n8n integrations. Every USD price and capability constraint below was pulled directly from the live public catalog (`GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en`) on 2026-12-26, and this breakdown explicitly notes where **fal.ai**, **Replicate**, and **OpenRouter** remain stronger fits.

If you build AI video pipelines outside mainland China, accessing Chinese frontier video engines—**ByteDance Seedance 2.6**, **Alibaba Wan 3.0**, **Kling 4.5**, and **MiniMax H3**—still breaks down at the exact same operational walls:

1. **Mainland KYC and phone verification:** Direct vendor consoles frequently require a mainland China mobile number, corporate real-name verification, or region-locked billing accounts before issuing an API key.
2. **Four incompatible async wire contracts:** Even after you get keys, `kling-4.5-preview` rejects `720p` and clips under `10s`, `minimax-h3-30s` requires a standalone `---` separator between its two 15-second beats, and `seedance-2.6-flash` switches per-second tiers depending on whether reference videos are attached.
3. **Unpredictable 30-second cost spikes:** Running a 30-second commercial clip on a per-second 1080p line can cost **$2.98–$3.64**, whereas routing that exact same 30-second duration to a flat-rate tier drops the spend to **$0.13–$1.43**—a **2x to 27x difference** depending on resolution and audio needs.

This guide breaks down the exact live USD cost math across 5-second drafts, 15-second ad spots, and 30-second shorts, documents four real HTTP/payload traps across these four engines, and ships a complete Python 3.12 pre-flight validator and crash-safe poller that talks to all four through one OpenAI-style endpoint (`POST https://lxmone.xyz/v1/videos`).

![Four Frontier Video Engines Unified Behind One OpenAI-Style Async Endpoint](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-26/body_01_workflow_en.png)

---

## Side-by-Side Protocol & Exact USD Cost Breakdown (Live 2026-12-26)

Instead of quoting vague "credits," every rate below comes verbatim from `GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en` (no API key required). You can also plug custom shot counts and durations into the interactive [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator).

| Live Model ID | Billing Mode | Live USD Rate | 5s Draft | 15s Ad | 30s Short | Duration & Resolution | Multimodal Reference Ceiling |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `seedance-2.6-flash` | Per-second | `$0.0398/s` (480p), `$0.0486/s` (720p), `$0.0993/s` (1080p) | `$0.199` (480p) / `$0.243` (720p) | `$0.729` (720p) | `$1.458` (720p) | 4–30s · 480p / 720p / 1080p | 10 imgs / 5 vids / 5 audios (<=20) |
| `seedance-2.6` | Per-second | `$0.0552/s` (720p), `$0.0993/s` (1080p), **`$0.1214/s` (4K)** | `$0.276` (720p) / **`$0.607` (4K)** | `$0.828` (720p) / `$1.821` (4K) | `$1.656` (720p) / `$3.642` (4K) | 5–30s · 720p / 1080p / 4K · Native Audio | 30 imgs / 10 vids / 10 audios (<=50) |
| `seedance-2.6-t` | Flat per request | **`$1.4339` flat** | `$1.434` | `$1.434` | **`$1.434`** (`$0.0478/s`) | 4–30s · 720p · Native Audio | 30 imgs / 10 vids / 10 audios (<=50) |
| `wan3.0-video` | Per-second | `$0.0332/s` (480p), `$0.0573/s` (720p), `$0.0773/s` (1080p) | `$0.166` (480p) / `$0.287` (720p) | `$0.860` (720p) / `$1.160` (1080p) | `$1.719` (720p) / `$2.319` (1080p) | 4–30s · 480p / 720p / 1080p | 10 imgs / 5 vids / 5 audios (<=20) |
| `wan3.0-fixed` | Flat per request | **`$1.2132` flat** | `$1.213` | `$1.213` | **`$1.213`** (`$0.0404/s`) | 5–30s · 720p / 1080p · Native Audio | 10 imgs / 5 vids / 5 audios (HTTPS) |
| `kling-4.5-preview` | Per-second | `$0.0552/s` (480p), `$0.1214/s` (1080p) | N/A (min `10s`) | `$0.828` (480p) / `$1.821` (1080p) | `$1.656` (480p) / `$3.642` (1080p) | **10–45s** · 480p / 1080p ONLY | 2 public HTTPS images (start/end) |
| `minimax-h3-8s` | Flat per request | **`$0.0662` flat** | **`$0.066`** (up to 8s) | N/A | N/A | 2–8s · 480p–2K · 48fps · F/L + Audio | 8 imgs / 3 vids / 3 audios (<=14) |
| `minimax-h3-30s` | Flat per request | **`$0.1323` flat** | N/A | N/A | **`$0.132`** (`$0.0044/s`) | Fixed 30s (15s+15s) · 720p · Audio | 9 imgs / 3 vids / 3 audios (<=15) |

### Three Non-Obvious Cost Findings from the Live Matrix

1. **Seedance 2.6 cut 4K pricing by 3.6x compared to Seedance 2.5:** On the older `seedance2.5h` line, 4K output bills at `$0.4411/s` (`$2.21` for 5 seconds). On the newly launched [`seedance-2.6`](https://lxmone.xyz/models/seedance-2-6-api) value line, 4K output bills at **`$0.1214/s`** (`$0.61` for 5 seconds) with native audio and up to 50 multimodal reference assets.
2. **Flat-rate breakeven thresholds are exact, not guesswork:**
   - For **Seedance 2.6 720p**, `seedance-2.6` (`$0.0552/s`) beats `seedance-2.6-t` (`$1.4339` flat) up to **25 seconds** (`25 * $0.0552 = $1.38`). At **26–30 seconds**, switching to `seedance-2.6-t` saves money immediately.
   - For **Wan 3.0 720p**, `wan3.0-video` (`$0.0573/s`) beats `wan3.0-fixed` (`$1.2132` flat) up to **21 seconds**; at **22–30 seconds** (or **16–30 seconds at 1080p**), `wan3.0-fixed` wins—and adds native audio plus photorealistic portrait support without face restrictions.
3. **MiniMax H3 owns rapid storyboarding and 30s faceless shorts:** At `$0.0662` flat for an 8-second clip with first/last frame control (`minimax-h3-8s`) and `$0.1323` flat for a 30-second audio-video clip (`minimax-h3-30s`), you can prototype 10 full 30-second narrative drafts for `$1.32` before committing your winning script to a 1080p/4K Seedance 2.6 or Kling 4.5 master.

---

## 4 Wire-Protocol & Billing Traps That Break Naive Video Clients

Standardizing authentication and endpoint routing behind `POST https://lxmone.xyz/v1/videos` removes 80% of multi-vendor glue code, but upstream model constraints still enforce strict validation rules. Ignoring them causes instant HTTP `400` failures or accidental double-billing.

![4 Cross-Engine Protocol and Billing Traps with Production Guards](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-26/body_02_benchmark_en.png)

### Trap 1: `kling-4.5-preview` Rejects `720p`, `<10s` Durations, and Base64 Images
Most wrapper scripts default to `resolution="720p"` and `duration=5`. On `kling-4.5-preview`, both values fail immediately because the model only accepts `480p` or `1080p`, requires an integer duration between **`10` and `45` seconds**, and accepts at most **2 public HTTPS URLs** for first/last frame control (no inline `data:image/...;base64` payloads and no reference videos/audio). Validate these constraints locally before sending the POST.

### Trap 2: Reference-Video Tier Surcharges on `seedance-2.6-flash` and `seedance-2.6-g`
When you only pass text or reference images to `seedance-2.6-flash`, 720p bills at `$0.0486/s` and 1080p at `$0.0993/s`. Attach a reference video, and the live catalog switches to the `with ref video` tier (`$0.0552/s` at 720p, `$0.1214/s` at 1080p; on `seedance-2.6-g`, 4K moves from `$0.4632/s` to `$0.5625/s`). Likewise, `wan3.0-video` bills output seconds **plus** input reference video duration. Always read `pricing_usd.video_tiers_usd` dynamically instead of assuming a single flat multiplier.

### Trap 3: `minimax-h3-30s` Needs an Explicit `---` Two-Segment Prompt Split
`minimax-h3-30s` renders a fixed 30-second clip by stitching two seamless 15-second segments (`15s + 15s`) at `1184x672` (16:9) or `672x1184` (9:16). If you feed it a single dense paragraph, the model compresses your pacing into the first half and drifts in the second. Put a standalone `---` line between Beat 1 (seconds 0–15) and Beat 2 (seconds 15–30), and never pass a non-30 duration.

### Trap 4: Blind Retries on `POST /v1/videos` Cause Duplicate Charges
Video rendering tasks take 40–240 seconds. If your HTTP client retries `POST /v1/videos` after a 60-second read timeout or transient `502`, the first request may already be running on an upstream GPU—billing you twice.

The fix is simple and mandatory for every production client:
- Set **`retries = 0`** on `POST /v1/videos`.
- Persist the returned `task_id` immediately to a local `.receipt.json` file.
- Poll `GET /v1/videos/{task_id}` idempotently every 8–12 seconds, honoring `Retry-After` on HTTP `429` (minimum 5s) and backing off on HTTP `409`.
- Stop immediately on `status == "failed"` (failed jobs are auto-refunded) or `status == "unverified"`—never auto-resubmit blindly.
- If a signed CDN download URL expires, fall back automatically to `GET /v1/videos/{task_id}/content` with your `Authorization: Bearer` header.

---

## Copy-Paste Python 3.12 Cost Router & Crash-Safe Video Client

This self-contained script fetches the live English USD catalog (automatically filtering out any non-ASCII model IDs), validates model-specific rules pre-flight, prints the exact USD estimate before sending a billable POST, persists a local `.receipt.json`, and downloads the finished MP4 safely.

```python
#!/usr/bin/env python3
"""Pre-flight validator, live USD cost estimator, and crash-safe poller for
Seedance 2.6, Wan 3.0, Kling 4.5, and MiniMax H3 via lxmone.xyz/v1.
Requires: pip install httpx
"""
from __future__ import annotations

import json
import os
import time
from pathlib import Path
from typing import Any

import httpx

BASE_URL = "https://lxmone.xyz"
CATALOG_URL = f"{BASE_URL}/api/v1/docs/model-catalog?lang=en"


def fetch_ascii_video_catalog(client: httpx.Client) -> dict[str, dict[str, Any]]:
    """Zero-auth live USD catalog fetch, filtering strictly to ASCII model IDs."""
    resp = client.get(CATALOG_URL, timeout=15.0)
    resp.raise_for_status()
    models = resp.json().get("data", {}).get("models", [])
    return {
        m["name"]: m
        for m in models
        if m.get("available")
        and m.get("purpose") == "video"
        and isinstance(m.get("name"), str)
        and m["name"].isascii()
    }


def validate_and_estimate_usd(
    catalog: dict[str, dict[str, Any]],
    model: str,
    prompt: str,
    duration: int,
    resolution: str = "720p",
    ref_images: list[str] | None = None,
    has_ref_video: bool = False,
) -> float:
    """Enforce upstream model constraints locally and return exact live USD cost."""
    if model not in catalog:
        raise ValueError(f"Model '{model}' is not currently available in the live catalog.")

    spec = catalog[model]
    caps = spec.get("capabilities") or {}
    pricing = spec.get("pricing_usd") or {}
    refs = ref_images or []

    # 1. Resolution check
    allowed_res = caps.get("resolutions") or []
    if allowed_res and resolution not in allowed_res:
        raise ValueError(f"{model} supports resolutions {allowed_res}, got '{resolution}'.")

    # 2. Duration check (fixed vs range)
    fixed = caps.get("fixed_seconds")
    if fixed:
        if duration not in fixed:
            raise ValueError(f"{model} only allows fixed durations {fixed}s, got {duration}s.")
    else:
        lo, hi = caps.get("min_seconds", 1), caps.get("max_seconds", 60)
        if not (lo <= duration <= hi):
            raise ValueError(f"{model} requires duration in [{lo}, {hi}]s, got {duration}s.")

    # 3. Model-specific protocol traps
    if model == "kling-4.5-preview":
        if len(refs) > 2 or any(u.startswith("data:") for u in refs):
            raise ValueError("kling-4.5-preview allows at most 2 public HTTPS URLs (no base64).")
    if model == "minimax-h3-30s" and "\n---\n" not in prompt:
        raise ValueError("minimax-h3-30s requires a standalone '---' line separating two 15s beats.")

    # 4. Live USD calculation
    if pricing.get("billing_mode") == "per_request":
        return round(float(pricing["per_request_usd"]), 4)

    tiers = pricing.get("video_tiers_usd") or []
    target_key = f"{resolution} (with ref video)" if has_ref_video else resolution
    tier = next((t for t in tiers if t["resolution"] == target_key), None)
    if tier is None:
        tier = next((t for t in tiers if t["resolution"] == resolution), None)
    rate = float(tier["price_usd"]) if tier else float(pricing.get("from_usd", 0.0))
    return round(rate * duration, 4)


def run_video_job(
    api_key: str,
    model: str,
    prompt: str,
    duration: int = 5,
    resolution: str = "720p",
    aspect_ratio: str = "16:9",
    ref_images: list[str] | None = None,
    receipt_path: Path = Path("video_job.receipt.json"),
    out_mp4: Path = Path("output.mp4"),
) -> Path:
    headers = {"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"}

    with httpx.Client(timeout=httpx.Timeout(120.0, connect=15.0)) as client:
        catalog = fetch_ascii_video_catalog(client)
        est_usd = validate_and_estimate_usd(catalog, model, prompt, duration, resolution, ref_images)
        print(f"[pre-flight ok] model={model} res={resolution} dur={duration}s est=${est_usd:.4f} USD")

        # Resume existing task_id if receipt already exists (zero double-billing)
        if receipt_path.is_file():
            task_id = json.loads(receipt_path.read_text(encoding="utf-8"))["task_id"]
            print(f"[resume] polling existing task_id={task_id}")
        else:
            payload: dict[str, Any] = {
                "model": model,
                "prompt": prompt,
                "aspect_ratio": aspect_ratio,
                "resolution": resolution,
            }
            if model.startswith("minimax-h3"):
                payload["seconds"] = duration
            else:
                payload["duration"] = duration
            if ref_images:
                payload["reference_images"] = ref_images

            # CRITICAL: single attempt only (retries=0) on billable POST
            post_resp = client.post(f"{BASE_URL}/v1/videos", headers=headers, json=payload)
            post_resp.raise_for_status()
            created = post_resp.json()
            task_id = created.get("id") or created.get("task_id") or created.get("data", {}).get("id")
            if not task_id:
                raise RuntimeError(f"Missing task_id in response: {created}")
            receipt_path.write_text(
                json.dumps({"task_id": task_id, "model": model, "est_usd": est_usd}, indent=2),
                encoding="utf-8",
            )
            print(f"[submitted] task_id={task_id} saved to {receipt_path}")

        # Idempotent GET polling loop
        deadline = time.monotonic() + 600.0
        while time.monotonic() < deadline:
            r = client.get(f"{BASE_URL}/v1/videos/{task_id}", headers={"Authorization": f"Bearer {api_key}"})
            if r.status_code == 429:
                wait_s = max(5, int(r.headers.get("Retry-After", "15")))
                time.sleep(wait_s)
                continue
            if r.status_code == 409:
                time.sleep(10)
                continue
            r.raise_for_status()
            data = r.json()
            status = str(data.get("status", "")).lower()

            if status in ("completed", "succeeded"):
                video_url = data.get("video_url") or data.get("url")
                dl = client.get(video_url, follow_redirects=True) if video_url else None
                if dl is None or dl.status_code >= 400:
                    dl = client.get(
                        f"{BASE_URL}/v1/videos/{task_id}/content",
                        headers={"Authorization": f"Bearer {api_key}"},
                        follow_redirects=True,
                    )
                dl.raise_for_status()
                out_mp4.write_bytes(dl.content)
                receipt_path.unlink(missing_ok=True)
                print(f"[done] saved {out_mp4} ({len(dl.content):,} bytes)")
                return out_mp4

            if status in ("failed", "unverified"):
                raise RuntimeError(
                    f"Task {task_id} stopped with status='{status}'. "
                    "Do not blind-resubmit; failed jobs auto-refund."
                )

            time.sleep(10)

        raise TimeoutError(f"Task {task_id} still running; re-run script to resume from {receipt_path}.")


if __name__ == "__main__":
    # Example: run Seedance 2.6 4K 5s (~$0.607 USD)
    key = os.environ["LXMONE_API_KEY"]
    run_video_job(
        api_key=key,
        model="seedance-2.6",
        prompt="Slow 35mm dolly push-in across a rain-slicked neon crosswalk at dusk, subtle steam and soft rain audio.",
        duration=5,
        resolution="4K",
    )
```

---

## Zero-Glue Open-Source Integrations (MCP, ComfyUI & n8n)

If you prefer not to maintain custom polling code at all, the exact pre-flight guards and live USD catalog checks above are already packaged in three MIT-licensed open-source clients:

![Exact 30-Second USD Cost Bars and 3 Open-Source Integration Paths](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-26/body_03_detail_en.png)

- **Coding Agents & Claude Desktop / Cursor / Cline (MCP):** [`wyun100/lxmone-mcp-server`](https://github.com/wyun100/lxmone-mcp-server) (`npx -y lxmone-mcp-server`, `v0.3.0`) ships 9 tools including zero-auth `get_model_pricing` so agents inspect live USD rates before running a render.
- **Zero-VRAM Visual Graphs (ComfyUI Official Registry):** [`wyun100/ComfyUI-WanYou-API`](https://github.com/wyun100/ComfyUI-WanYou-API) (`comfy node install comfyui-wanyou-api`, `v0.2.1`) runs Seedance, Wan 3.0, Kling 4.5, MiniMax H3, and Seedream 5.5 directly inside ComfyUI without local GPU weights.
- **No-Code Automation & Faceless Video Factories (n8n):** [`wyun100/n8n-nodes-lxmone`](https://github.com/wyun100/n8n-nodes-lxmone) (`npm i n8n-nodes-lxmone`) replaces fragile `HTTP Request -> Wait -> Switch` loops with built-in auto-polling, `usableAsTool: true` AI Agent support, and 3 ready-to-import JSON workflow templates.

---

## Honest Trade-Offs: Where fal.ai, Replicate & OpenRouter Shine—and Where lxmone.xyz Fits

No single gateway is right for every stack. Before choosing an integration, weigh the real trade-offs:

- **Use fal.ai** if your pipeline is centered on Western low-latency GPU inference, custom Flux LoRAs, instant credit-card billing, or US/EU edge webhooks.
- **Use Replicate** if you need to deploy custom Cog containers, host private open-weight fine-tunes, or pin reproducible community checkpoints.
- **Use OpenRouter** if your primary need is the broadest LLM text-model routing catalog, enterprise zero-data-retention controls, or team seat invoicing.
- **Use [lxmone.xyz](https://lxmone.xyz/models/seedance-2-6-api)** when you specifically want one OpenAI-style key for Chinese frontier video and image models (**Seedance 2.6**, **Wan 3.0**, **Kling 4.5**, **MiniMax H3**, **PixVerse V7**, **HappyWan**, **Seedream 5.5**) without mainland China KYC or phone registration:
  - **Billing model:** `Pay-As-You-Go · No Monthly Fee · Credits Never Expire · Failed Jobs Auto-Refunded`
  - **Current payment rail (honest status):** On-chain **USDT / USDC starting from `$2`** is live today with zero subscription commitment. (Traditional card checkout is not live yet—if card billing is a hard requirement for your org today, fal.ai or Replicate is the smoother immediate option.)
  - **Cost estimation:** Model multi-shot campaign totals before spending a cent with the [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator) or inspect the raw live catalog at `https://lxmone.xyz/api/v1/docs/model-catalog?lang=en`.

Questions, bug reports, or PRs on the open-source clients are always welcome via GitHub (`wyun100`), email (`support@lxmone.xyz`), or Telegram (`@canxueone`).
