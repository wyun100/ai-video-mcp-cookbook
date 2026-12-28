![Calling ByteDance Seedance 2.6 (Up to 4K) Across Python, TypeScript, Open WebUI, n8n and ComfyUI](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-28/cover_devto_1000x420_en.png)

> **Disclosure:** I maintain [lxmone.xyz](https://lxmone.xyz/) and its MIT-licensed Python/TypeScript examples, Open WebUI tool, n8n community node, and ComfyUI node pack. Every USD rate and capability limit below was pulled directly from the live public catalog (`GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en`) on `2026-12-28`, and the closing section explicitly notes where **fal.ai**, **Replicate**, and **OpenRouter** are stronger fits.

ByteDance's **Seedance 2.6** family brings native 4K video output, up to 50 multimodal reference assets (images, videos, and audio clips), first/last-frame control, and built-in synchronized audio to production pipelines. For developers working outside mainland China, however, actually calling Seedance 2.6 in code has historically meant fighting mainland KYC walls, regional phone verification, or proprietary SDKs that break every time a new model tier drops.

Even worse, **Seedance 2.6 is not a single SKU**—it ships as **5 distinct API lines** with completely different billing curves (per-second vs flat-rate), asset limits, and URL constraints. Picking the wrong line for a 25-second clip can quietly double your render bill, and wiring naive retry loops on a 90-second async video render is the fastest way to double-bill your own account.

This engineering guide breaks down:
1. All **5 live Seedance 2.6 API lines** with exact USD math and the flat-rate crossover points.
2. Production-safe **Python & TypeScript** patterns (single-attempt POST, `Idempotency-Key`, `429`/`409` polling backoff, and `unverified` task recovery).
3. Copy-paste integrations across **Open WebUI**, **n8n** (both n8n Cloud native nodes and `n8n-nodes-lxmone`), and **ComfyUI** (zero local VRAM 4K continuity).

---

## 1. All 5 Seedance 2.6 Lines: Exact Live USD Rates & Crossover Math

Every Seedance 2.6 line on [`lxmone.xyz`](https://lxmone.xyz/models/seedance-2-6-api) uses **Protocol A** (`POST https://lxmone.xyz/v1/videos` -> poll `GET https://lxmone.xyz/v1/videos/{task_id}`) with the `seconds` integer duration parameter. Here are the live USD rates and capability constraints verified on `2026-12-28`:

| Model ID | Resolutions | Duration | Reference Limits | Native Audio | Live USD Price | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`seedance-2.6`** | `720p`, `1080p`, `4K` | 5–30s | Up to 50 total (30 img / 10 vid / 10 aud) | Yes | `720p` **$0.0552/s** · `1080p` **$0.0993/s** · `4K` **$0.1214/s** | Flagship value 4K hero shots & multi-ref continuity |
| **`seedance-2.6-flash`** | `480p`, `720p`, `1080p` | 4–30s | Up to 20 total (10 img / 5 vid / 5 aud) | No | `480p` **$0.0398/s** · `720p` **$0.0486/s** (`$0.0552/s` w/ ref video) · `1080p` **$0.0993/s** (`$0.1214/s` w/ ref video) | Fast iteration, 480p motion tests, high-volume drafts |
| **`seedance-2.6-flash-t`** | `480p`, `720p` | 4–30s | 10 img + 5 aud (**public HTTPS URLs only**; no ref video, no F/L frames) | No | **$0.7721 flat / request** | Flat-rate 16–30s silent B-roll & Shorts backgrounds |
| **`seedance-2.6-t`** | Fixed `720p` | 4–30s | Up to 50 total (30 img / 10 vid / 10 aud) + F/L frames | Yes | **$1.4339 flat / request** | Long 26–30s multi-reference stories with synced audio |
| **`seedance-2.6-g`** | `720p`, `1080p`, `4K` | 4–30s | Up to 50 total + F/L frames + video extend/edit | No | `720p` **$0.0993/s** (`$0.1214/s` w/ ref vid) · `1080p` **$0.2978/s** · `4K` **$0.4632/s** (`$0.5625/s` w/ ref vid) | Official-relay video extension & editing workflows |

![Seedance 2.6 Multi-Stack Architecture](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-28/body_01_workflow_en.png)

### The Two Flat-Rate Crossover Rules Every Builder Should Memorize

Instead of guessing per-second vs flat-rate, check two simple thresholds:

1. **Flash tier crossover (`>= 16 seconds` at `720p`):**
   - `seedance-2.6-flash` at `720p` costs `$0.0486/s`.
   - At `15s`: `15 × $0.0486 = $0.7290` (per-second wins).
   - At `16s`: `16 × $0.0486 = $0.7776` > **`$0.7721` flat** on `seedance-2.6-flash-t`.
   - At `30s`: per-second costs `$1.4580`, while **`seedance-2.6-flash-t` stays `$0.7721` flat** (**47% cheaper**—just remember `seedance-2.6-flash-t` requires public HTTPS URLs for any reference images and does not accept reference videos).
2. **Full 50-asset audio tier crossover (`> 26 seconds` at `720p`):**
   - `seedance-2.6` at `720p` costs `$0.0552/s`.
   - At `26s`: `26 × $0.0552 = $1.4352` > **`$1.4339` flat** on `seedance-2.6-t`.
   - At `30s`: per-second costs `$1.6560`, while **`seedance-2.6-t` stays `$1.4339` flat** with full 50-asset references and native audio.
3. **4K hero establishing shots (`5s–10s`):**
   - A 5-second **4K** clip with native audio on `seedance-2.6` costs **`$0.6070`** (`5 × $0.1214`). Draft your motion first on `seedance-2.6-flash` at `480p` (`5 × $0.0398 = $0.1990`), then promote only approved prompts to 4K.

You can model custom clip lengths and multi-shot episode budgets anytime in the live [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator).

![Seedance 2.6 Five-Line Live Pricing and Reliability Matrix](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-28/body_02_benchmark_en.png)

---

## 2. Stack 1: Production-Safe Python & TypeScript (`seedance-2.6-api-examples`)

The #1 bug in DIY video API scripts is wrapping `POST /v1/videos` in an automatic retry library (`tenacity`, `axios-retry`, or `fetch` retry wrappers). When an upstream gateway takes 35 seconds to accept a heavy 4K render and your HTTP client times out at 30 seconds, blindly retrying submits a **second billable video job**.

The safe pattern (implemented cleanly across both Python and TypeScript in [`wyun100/seedance-2.6-api-examples`](https://github.com/wyun100/seedance-2.6-api-examples)) obeys four rules:
1. **Single-attempt POST** with a deterministic `Idempotency-Key` header.
2. **Idempotent GET polling** that honors `Retry-After` on HTTP `429` and continues gracefully on HTTP `409`.
3. **Immediate halt on `unverified` or timeout**, returning the `task_id` so you can inspect `GET /v1/videos/{task_id}` later without re-billing.
4. **Auth-header stripping on media downloads** so your Bearer key is never sent to third-party signed storage CDNs.

### Minimal Production Python Client

```python
import os
import time
import uuid
import requests

BASE = "https://lxmone.xyz"
API_KEY = os.environ["LXMONE_API_KEY"]
AUTH_HEADERS = {"Authorization": f"Bearer {API_KEY}"}


def submit_seedance_26(
    prompt: str,
    model: str = "seedance-2.6",
    seconds: int = 5,
    resolution: str = "4K",
    aspect_ratio: str = "16:9",
    reference_images: list[str] | None = None,
) -> str:
    """Single-attempt billable POST with Idempotency-Key (never blind-retry)."""
    payload = {
        "model": model,
        "prompt": prompt,
        "seconds": seconds,
        "resolution": resolution,
        "aspect_ratio": aspect_ratio,
    }
    if reference_images:
        payload["reference_images"] = reference_images
    if model in ("seedance-2.6", "seedance-2.6-t"):
        payload["generate_audio"] = True

    resp = requests.post(
        f"{BASE}/v1/videos",
        headers={
            **AUTH_HEADERS,
            "Content-Type": "application/json",
            "Idempotency-Key": f"s26-{uuid.uuid4().hex[:16]}",
        },
        json=payload,
        timeout=120,
    )
    resp.raise_for_status()
    body = resp.json()
    return body.get("id") or body.get("task_id") or body["data"]["id"]


def poll_video_task(task_id: str, max_wait_seconds: int = 600) -> dict:
    """Idempotent GET poller with 429/409 backoff and clean unverified exit."""
    deadline = time.time() + max_wait_seconds
    while time.time() < deadline:
        resp = requests.get(
            f"{BASE}/v1/videos/{task_id}",
            headers=AUTH_HEADERS,
            timeout=30,
        )
        if resp.status_code == 429:
            retry_after = max(5, int(resp.headers.get("Retry-After", "15")))
            time.sleep(retry_after)
            continue
        if resp.status_code == 409:
            time.sleep(10)
            continue
        resp.raise_for_status()
        data = resp.json()
        status = str(data.get("status", "")).lower()
        if status in ("completed", "succeeded"):
            return data
        if status in ("failed", "unverified"):
            raise RuntimeError(
                f"Task {task_id} ended with status={status}. "
                f"Inspect {BASE}/v1/videos/{task_id} before submitting a new job."
            )
        time.sleep(10)
    raise TimeoutError(
        f"Task {task_id} timed out. Recover later via GET {BASE}/v1/videos/{task_id} (do not re-POST)."
    )


if __name__ == "__main__":
    tid = submit_seedance_26(
        prompt="Slow anamorphic push-in across a rain-slicked harbor rooftop at twilight, warm amber streetlights reflecting in puddles, subtle sea mist.",
        model="seedance-2.6",
        seconds=5,
        resolution="4K",
    )
    result = poll_video_task(tid)
    video_url = (result.get("metadata") or {}).get("direct_url") or result.get("video_url")
    # Download MP4 without forwarding Authorization header to third-party CDN
    mp4 = requests.get(video_url, timeout=180)
    mp4.raise_for_status()
    with open(f"seedance26_{tid}.mp4", "wb") as fh:
        fh.write(mp4.content)
    print(f"Saved seedance26_{tid}.mp4 ({len(mp4.content)} bytes)")
```

The matching **TypeScript** script, zero-auth live USD catalog checker, and multi-reference `seedance-2.6-flash-t` HTTPS validator are all MIT-licensed in [`https://github.com/wyun100/seedance-2.6-api-examples`](https://github.com/wyun100/seedance-2.6-api-examples).

---

## 3. Stack 2: Chat-Native Video Rendering Inside Open WebUI

If your team or clients prefer generating videos directly inside chat rather than running CLI scripts, import our MIT-licensed Open WebUI Tool ([`wyun100/openwebui-lxmone-video`](https://github.com/wyun100/openwebui-lxmone-video)):

1. Import `openwebui_lxmone_video_tool.py` under **Workspace -> Tools** (or install from Open WebUI Community).
2. Open **Tool Valves** and set `LXMONE_API_KEY` (optionally set `DEFAULT_VIDEO_MODEL = "seedance-2.6"` or `"seedance-2.6-flash"`).
3. Ask any chat model to check live prices first (`list_live_models_and_pricing` runs zero-auth), render clips via `generate_video`, or recover a long render safely via `check_video_task`.

Every outbound request is SSRF-pinned strictly to `https://lxmone.xyz`, and if a render hits a timeout or `unverified` state, the tool halts cleanly and prints the exact `task_id` for zero-cost status recovery.

---

## 4. Stack 3: Automated Daily Video Pipelines in n8n (Cloud & Self-Hosted)

Depending on whether you run **n8n Cloud** or **self-hosted n8n**, you now have two drop-in paths in [`wyun100/n8n-nodes-lxmone`](https://github.com/wyun100/n8n-nodes-lxmone):

- **n8n Cloud (zero community node install required):** Import `templates/04-daily-reddit-to-shorts-auto-factory-cloud-native.json` (37 built-in native n8n nodes). It fetches any daily RSS feed, deduplicates against Google Sheets, checks live USD rates, scores virality with `gpt-6.2-sol`, asks for **Telegram Human-in-the-Loop approval** before spending a cent, renders a 30s video + 9:16 `seedream-5.5` cover + `seed-tts-3.0` MP3 narration in parallel, archives to Google Drive, and logs the exact USD spend. Switch `video_model` in `Set Channel Config` between `minimax-h3-30s` (`~$0.23/run`), `seedance-2.6-flash-t` (`~$0.87/run`), `wan3.0-fixed` (`~$1.31/run`), or `seedance-2.6-t` (`~$1.53/run`).
- **Self-hosted n8n (`n8n-nodes-lxmone` v0.1.3):** Install via **Settings -> Community Nodes -> `n8n-nodes-lxmone`** (`"dependencies": {}`, `usableAsTool: true`) to collapse entire `Submit -> Wait -> Poll -> Switch` loops into a single `Video: Generate` node supporting all 5 Seedance 2.6 lines.

---

## 5. Stack 4: Zero-VRAM 4K Multi-Shot Continuity in ComfyUI

For visual directors who want node-graph control without buying a 48GB GPU, [`ComfyUI-WanYou-API`](https://github.com/wyun100/ComfyUI-WanYou-API) (`v0.2.2`, live in **ComfyUI-Manager** and **Comfy Official Registry**) exposes `last_frame` as a standard ComfyUI `IMAGE` tensor:

```bash
comfy node install comfyui-wanyou-api
```

Save your key on a single line in `ComfyUI/user/lxmone_api_key.txt` (keeping exported `.json` graphs 100% secret-free), then drag `examples_en/seedance_2_6_4k_multishot_continuity_workflow.json` onto your canvas:
- **Group 1 (`seedream-5.5` + `gpt-image-2.6`):** Generates character + environment plates and fuses a locked 16:9 opening keyframe (`~$0.057`).
- **Group 2 (`seedance-2.6` 4K, 5s):** Renders the establishing hero shot with native audio (`$0.6070`) and decodes its final frame.
- **Group 3 (`seedance-2.6-flash` 720p, 8s -> `minimax-h3-8s` 8s):** Chains Shot 1's `last_frame` straight into Shot 2 (`$0.3888`) and Shot 3 (`$0.0662`), producing a coherent 21-second 3-shot sequence for **`~$1.12` total** with a bundled `WanYouVideoQuery` recovery node.

![Seedance 2.6 Crossover Cost Breakdown and 4-Stack Ecosystem](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-28/body_03_detail_en.png)

---

## 6. Billing Honesty & When Other Providers Fit Better

Transparency saves every developer hours of integration dead ends:

- **How `lxmone.xyz` billing works:** `Pay-As-You-Go · No Monthly Fee · Credits Never Expire · Failed Jobs Auto-Refunded`, funded via **on-chain USDT / USDC starting from `$2`**. You can check live 24h upstream health anytime at [`https://lxmone.xyz/status`](https://lxmone.xyz/status) and full USD rates at [`https://lxmone.xyz/pricing`](https://lxmone.xyz/pricing).
- **When competitors are a better fit:**
  - Choose **[fal.ai](https://lxmone.xyz/compare/fal-ai-alternative)** or **[Replicate](https://lxmone.xyz/compare/replicate-alternative)** if your organization requires corporate credit-card or invoice billing, dedicated Western GPU hosting, or custom fine-tuned open-weight Flux/LoRA endpoints.
  - Choose **OpenRouter** if your workload is strictly text/LLM routing with broad Western enterprise compliance requirements.
  - Use **`lxmone.xyz`** when you want one OpenAI-compatible API key covering frontier Chinese + global video and image models (**Seedance 2.6 up to 4K**, **Wan 3.0**, **Kling 4.5 Preview**, **MiniMax H3**, **PixVerse V7**, **Seedream 5.5**, **GPT-Image-2.6**) with transparent USD pricing, zero mainland KYC friction, and ready-made MIT integrations across Python, TypeScript, Open WebUI, n8n, and ComfyUI.

### Quick Links
- **Seedance 2.6 API Docs & Specs:** https://lxmone.xyz/models/seedance-2-6-api
- **AI Video API Cost Calculator:** https://lxmone.xyz/tools/ai-video-api-cost-calculator
- **Live Public USD Catalog JSON (Zero-Auth):** `https://lxmone.xyz/api/v1/docs/model-catalog?lang=en`
- **Python & TypeScript Examples (MIT):** https://github.com/wyun100/seedance-2.6-api-examples
- **Open WebUI Video Tool (MIT):** https://github.com/wyun100/openwebui-lxmone-video
- **n8n Community Node & 4 Templates (MIT):** https://github.com/wyun100/n8n-nodes-lxmone
- **ComfyUI Zero-VRAM Node Pack (MIT):** https://github.com/wyun100/ComfyUI-WanYou-API
