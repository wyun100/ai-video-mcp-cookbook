# Real-Time Zero-Auth USD Pricing & Video Budget Guardrails in Claude Code, Cursor & Cline (lxmone-mcp-server v0.3.1)

Ask an autonomous coding agent in Claude Code, Cursor, or Cline to generate a 5-second product hero clip, and two expensive failures happen fast. First, without live price awareness, the agent skips a `$0.2430` 5s 720p `seedance-2.6-flash` draft (`5 x $0.0486/s`) and submits a 10s 4K `seedance-2.6-g` render at `$6.6180` (`10 x $0.6618/s`)—a **27.23x single-clip spend spike**, or **34.49x** (`$8.3820`) with a reference video at `$0.8382/s`. Second, when a GPU render exceeds a 60-second client timeout, a naive retry loop re-submits `POST /v1/videos` and bills the same prompt twice before an MP4 hits disk.

> Disclosure: I maintain [lxmone.xyz](https://lxmone.xyz/) and `lxmone-mcp-server`. Every tool signature, MCP Tool Annotation, SSRF rule, npm weekly download figure, and live USD rate below was verified against `wyun100/lxmone-mcp-server@0.3.1` and `GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en` on 2027-01-01.

`lxmone-mcp-server@0.3.1` (MIT, active in the [Official MCP Registry](https://registry.modelcontextprotocol.io/) as `io.github.wyun100/lxmone-mcp-server` with `server.json` manifest `v0.3.3`, listed on [Glama](https://glama.ai/mcp/servers/wyun100/lxmone-mcp-server)) separates zero-auth price discovery from billable execution at the protocol layer. From 2026-12-24 to 2026-12-30, `lxmone-mcp-server` logged **727 weekly npm downloads** (**1,257** over 30 days) alongside **1,317 weekly downloads** for `n8n-nodes-lxmone`.

---

## 1. Client Configs: Zero-Auth Discovery First, Paid Renders on Opt-In

In `lxmone-mcp-server@0.3.1`, three read-only discovery and pricing tools run with **no `LXMONE_API_KEY`**. Connect the server, inspect live availability and USD/s quotes across all 98 currently active models, and add an API key only when you are ready to generate.

### Local `stdio` (`mcp.json` for Claude Desktop, Cursor, Windsurf, Cline)

Omit `"env"` completely for zero-auth model discovery and USD quotes; add `LXMONE_API_KEY` when unlocking generation and authenticated polling:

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

### Hosted Streamable HTTP (`.cursor/mcp.json`, Zero Local Install)

To avoid spawning local `npx` processes and enforce server-side origin pinning, point your client to `https://lxmone.xyz/mcp`:

```json
{
  "mcpServers": {
    "lxmone": {
      "url": "https://lxmone.xyz/mcp",
      "headers": {
        "Authorization": "Bearer sk-your-key-from-lxmone-xyz"
      }
    }
  }
}
```

### Claude Code CLI & Companion MIT Agent Skill

```bash
# Local stdio (fresh catalog reads per query)
claude mcp add lxmone -e LXMONE_API_KEY=sk-your-key-from-lxmone-xyz -- npx -y lxmone-mcp-server

# Hosted Streamable HTTP (zero local Node process)
claude mcp add --transport http lxmone https://lxmone.xyz/mcp --header "Authorization: Bearer sk-your-key-from-lxmone-xyz"
```

The repo also ships a companion MIT Agent Skill (`skills/lxmone-multimodal/SKILL.md`) with a zero-dependency Node CLI (`skills/lxmone-multimodal/scripts/lxmone_cli.mjs`), installable via `npx skills add wyun100/lxmone-mcp-server` and submitted to [`VoltAgent/claude-code-skills#1936`](https://github.com/VoltAgent/claude-code-skills/pull/1936).

---

## 2. The 9 MCP Tools & Tool Annotations (`src/server.ts`)

In `src/server.ts`, every tool declares standard MCP Tool Annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so Claude Code, Cursor, and Cline auto-approve read-only USD lookups while requiring human sign-off—and suppressing automatic retries—on billable generation calls.

![MCP v0.3.1 Cost-Aware Multimodal Architecture: 9 Tools Across 3 Safety Tiers](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2027-01-01/body_01_workflow_en.png)

| Tier | Tool Name | Parameters | Auth | `readOnly` | `destructive` | `idempotent` | `openWorld` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Zero-Auth Read** | `list_multimodal_models` | `purpose` (`video\|image\|audio\|language\|all`, def `video`), `family?`, `base_url?` | No | `true` | `false` | `true` | `true` |
| **Zero-Auth Read** | `get_model_pricing` | `purpose`, `family?`, `model?`, `base_url?` | No | `true` | `false` | `true` | `true` |
| **Zero-Auth Read** | `recommend_video_workflow` | `use_case`, `has_reference_images`, `budget_priority` | No | `true` | `false` | `true` | `false` (local) |
| **Auth Poll** | `get_video_task` | `task_id`, `save_to_path?`, `base_url?` | Yes | `true` | `false` | `true` | `true` |
| **Auth Poll** | `get_audio_task` | `task_id`, `save_to_path?`, `base_url?` | Yes | `true` | `false` | `true` | `true` |
| **Billable Gen** | `generate_video` | `model`, `prompt`, `duration`, `aspect_ratio`, `resolution`, `reference_images?`, `reference_videos?`, `reference_audios?`, `last_frame_image?`, `wait?`, `save_to_path?`, `base_url?` | Yes | `false` | `false` | `false` | `true` |
| **Billable Gen** | `generate_image` | `model`, `prompt`, `size?`, `source_images?`, `save_to_path?`, `base_url?` | Yes | `false` | `false` | `false` | `true` |
| **Billable Gen** | `generate_audio` | `model`, `text`, `voice_id?`, `reference_images?`, `reference_videos?`, `reference_audios?`, `callback_url?`, `wait?`, `save_to_path?`, `base_url?` | Yes | `false` | `false` | `false` | `true` |
| **Billable Gen** | `generate_music` | `model`, `prompt`, `instrumental?`, `tags?`, `title?`, `base_url?` | Yes | `false` | `false` | `false` | `true` |

Under the hood in `src/client.ts`:
- `fetchModelCatalog` queries `GET /api/v1/docs/model-catalog` (filtering `available === true`, falling back to embedded `FALLBACK_MODELS` only during an upstream outage), while `fetchModelPricing` hits `GET /api/v1/model-plaza`. Both share `CATALOG_CACHE_TTL_MS = 60_000` (60s TTL in remote HTTP mode; `stdio` passes `forceRefresh = !isRemote` for fresh reads) and an `8,000ms` abort timeout.
- Marking all four billable tools `idempotentHint: false` signals MCP hosts never to replay a timed-out render, while `get_video_task` and `get_audio_task` stay `readOnlyHint: true, idempotentHint: true` for safe polling.

---

## 3. Zero-Auth Pre-Flight USD Budget Gate (Python 3)

For CI pipelines and autonomous scripts that need a hard numeric ceiling in code, query `GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en` with zero credentials. The zero-dependency script below verifies `available is True`, reads `pricing_usd.video_tiers_usd`, calculates exact 4-decimal USD cost, and raises `BudgetExceededError` before any `POST /v1/videos` request leaves your host:

```python
import json
import os
import urllib.request
import uuid

CATALOG_URL = "https://lxmone.xyz/api/v1/docs/model-catalog?lang=en"
VIDEOS_URL = "https://lxmone.xyz/v1/videos"


class BudgetExceededError(RuntimeError):
    """Raised when a live catalog quote exceeds the hard USD cap."""


def fetch_live_video_quote(
    model_name: str,
    resolution: str,
    seconds: int,
    has_ref_video: bool = False,
) -> dict:
    req = urllib.request.Request(
        CATALOG_URL,
        headers={"Accept": "application/json", "User-Agent": "lxmone-budget-gate/1.0"},
    )
    with urllib.request.urlopen(req, timeout=8) as resp:
        models = json.loads(resp.read().decode("utf-8"))["data"]["models"]

    entry = next((m for m in models if m.get("name") == model_name), None)
    if entry is None:
        raise ValueError(f"Model not found in live catalog: {model_name}")
    if not entry.get("available", False):
        raise RuntimeError(f"Model currently paused (available=false): {model_name}")

    tiers = entry.get("pricing_usd", {}).get("video_tiers_usd", [])
    target = f"{resolution} (with ref video)" if has_ref_video else resolution
    tier = next((t for t in tiers if t.get("resolution") == target), None)
    if tier is None and has_ref_video:
        tier = next((t for t in tiers if t.get("resolution") == resolution), None)
    if tier is None:
        raise ValueError(f"Tier {target!r} unavailable for {model_name}")

    rate = float(tier["price_usd"])
    return {
        "model": model_name,
        "resolution": tier["resolution"],
        "seconds": seconds,
        "rate_per_sec_usd": rate,
        "estimated_usd": round(rate * seconds, 4),
    }


def submit_video_with_cap(
    model_name: str,
    prompt: str,
    resolution: str,
    seconds: int,
    max_usd: float,
    has_ref_video: bool = False,
) -> dict:
    quote = fetch_live_video_quote(model_name, resolution, seconds, has_ref_video)
    if quote["estimated_usd"] > max_usd:
        raise BudgetExceededError(
            f"Blocked {model_name} ({quote['resolution']}, {seconds}s): "
            f"${quote['estimated_usd']:.4f} > cap ${max_usd:.4f}"
        )

    payload = json.dumps(
        {"model": model_name, "prompt": prompt, "resolution": resolution, "seconds": seconds}
    ).encode("utf-8")

    # Single-attempt POST: optional caller Idempotency-Key + zero retry loops
    req = urllib.request.Request(
        VIDEOS_URL,
        data=payload,
        method="POST",
        headers={
            "Authorization": f"Bearer {os.environ['LXMONE_API_KEY']}",
            "Content-Type": "application/json",
            "Idempotency-Key": f"agent-gate-{uuid.uuid4()}",
        },
    )
    with urllib.request.urlopen(req, timeout=90) as resp:
        return json.loads(resp.read().decode("utf-8"))


if __name__ == "__main__":
    draft = fetch_live_video_quote("seedance-2.6-flash", "720p", 5)
    flagship = fetch_live_video_quote("seedance-2.6-g", "4K", 10)
    print(f"Draft 5s 720p:   ${draft['estimated_usd']:.4f}")
    print(f"Flagship 10s 4K: ${flagship['estimated_usd']:.4f} ({flagship['estimated_usd']/draft['estimated_usd']:.2f}x)")
```

Running this script with zero API key returns live catalog figures immediately: `Draft 5s 720p: $0.2430` vs `Flagship 10s 4K: $6.6180 (27.23x)`. Enforcing `max_usd=1.50` stops an unintended `$6.6180` render before authentication ever fires.

---

## 4. Verified 2027-01-01 Live USD Pricing & 4 Budget Scenarios

On 2027-01-01 (`generated_at: 2027-01-01T14:09:43+08:00`), the catalog listed **200 total models**: **98 LIVE (`available: true`)** (52 video, 24 image, 20 language, 2 audio) and **102 PAUSED (`available: false`)**. Checking `available: true` dynamically prevents hardcoded agents from calling paused queues.

![Verified 2027-01-01 Live USD Budget Tiers and MCP Quickstart](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2027-01-01/body_03_detail_en.png)

### Live Per-Second Official-Relay Video Lines (`available: true` on 2027-01-01)

| Live Video Model | Duration | Per-Second USD Rates | 5s Clip | 10s Clip | Best Agent Role |
| --- | --- | --- | --- | --- | --- |
| `seedance-2.6-flash` | 4-30s | 480p `$0.0398` · 720p `$0.0486` (`$0.0552` ref) · 1080p `$0.0993` (`$0.1214` ref) | 720p `$0.2430` · 1080p `$0.4965` | 720p `$0.4860` · 1080p `$0.9930` | Default fast draft & 1080p production |
| `wan3.0-video` | 4-30s | 480p `$0.0332` · 720p `$0.0573` · 1080p `$0.0773` | 720p `$0.2865` · 1080p `$0.3865` | 720p `$0.5730` · 1080p `$0.7730` | Lowest-cost live 1080p batch line |
| `wan3.0-video-s` | 4-30s | 480p `$0.0332` · 720p `$0.0552` · 1080p `$0.0662` | 720p `$0.2760` · 1080p `$0.3310` | 720p `$0.5520` · 1080p `$0.6620` | Image + audio reference 1080p |
| `happywan` | 4-45s | 480p `$0.0398` · 720p `$0.0552` (`$0.0728` ref) · 1080p `$0.1059` (`$0.1434` ref) | 720p `$0.2760` · 1080p `$0.5295` | 720p `$0.5520` · 1080p `$1.0590` | Multi-reference scenes (up to 70 refs) |
| `kling-4.5-preview` | 10-45s | 480p `$0.0552` · 1080p `$0.1214` | N/A (min 10s) | 480p `$0.5520` · 1080p `$1.2140` | Smooth 10-45s camera motion |
| `pixverse-v7` | 4-60s | 480p `$0.0552` · 720p `$0.0773` · 1080p `$0.1059` · 2K `$0.1500` | 1080p `$0.5295` · 2K `$0.7500` | 1080p `$1.0590` · 2K `$1.5000` | Up to 60s clips & 2K native audio |
| `seedance-2.6-g` | 4-30s | 720p `$0.0993` (`$0.1214` ref) · 1080p `$0.4302` (`$0.5405`) · 4K `$0.6618` (`$0.8382`) | 1080p `$2.1510` · 4K `$3.3090` | 1080p `$4.3020` · 4K `$6.6180` | Final 4K flagship master after review |

*(Live flat-rate video lines—`minimax-h3-8s` `$0.0662/req`, `minimax-h3-15s` `$0.0882/req`, `minimax-h3-30s` `$0.1323/req`, `seedance-2.6-flash-t` `$0.7721/req`, `happywan-prime-fixed` `$1.0589/req`, `wan3.0-fixed` `$1.2132/req`, and `seedance-2.6-t` `$1.8750/req`—are also live, though per-second official-relay lines remain preferable for predictable queues.)*

**Live Image & TTS Companion Models**: `gpt-image-2.6` (`$0.0044/img`), `seedream-5.5` (`$0.0264/img`), `nano-banana-3` (`$0.0441/img`), `Midjourney-v8.2` (`$0.0332/req`), `seed-audio-1.5` (`$0.0066/s`), and `seed-tts-3.0` (`$0.0662/1K chars`).

### 4 Python-Verified Agent Budget Tiers

| Tier | Exact Live Line Items | Total USD | Jump vs Draft |
| --- | --- | --- | --- |
| **1. Fast Draft** | `1x seedream-5.5` (`$0.0264`) + `1x 5s 720p seedance-2.6-flash` (`$0.2430`) | **`$0.2694`** | `1.00x` |
| **2. 3-Shot 1080p Batch** | `3x seedream-5.5` (`$0.0792`) + `3x 5s 1080p wan3.0-video` (`$1.1595`) | **`$1.2387`** (`$0.4129/shot`) | `4.60x` |
| **3A. 10s 1080p + Voice** | `1x 10s 1080p kling-4.5-preview` (`$1.2140`) + `1K chars seed-tts-3.0` (`$0.0662`) | **`$1.2802`** | `4.75x` |
| **3B. 10s 2K + Voice** | `1x 10s 2K pixverse-v7` (`$1.5000`) + `1K chars seed-tts-3.0` (`$0.0662`) | **`$1.5662`** | `5.81x` |
| **4. 10s 4K Master** | `1x 10s 4K seedance-2.6-g` (`10 x $0.6618`) — or `$8.3820` w/ ref video | **`$6.6180`** (`$8.3820` ref) | **`24.57x` bundle / `27.23x` clip** (`34.49x` ref) |

Estimate custom clip combinations interactively in the [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator).

---

## 5. Production Guards in `src/client.ts`, `src/http.ts` & `src/ssrf.ts`

Pre-flight pricing stops wrong-tier spend; server-side guards stop double-billing, poll crashes, and SSRF leaks.

![Why lxmone-mcp-server v0.3.1 Production Guardrails Beat Raw Agent Shell Scripts](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2027-01-01/body_02_benchmark_en.png)

### At-Most-Once Billable POST & Polling State Machine (`src/client.ts`)

1. **Single-attempt POST, zero auto-retry**: `submitVideoTask` sends one `POST` (`AbortSignal.timeout(90_000)`) and never auto-resubmits. With `wait=false`, it returns `task_id` immediately with `"Do NOT re-submit blindly"` so the agent moves to `get_video_task`. Note that `src/client.ts` in `v0.3.1` relies on single-attempt POST plus `idempotentHint: false` rather than injecting an `Idempotency-Key` header itself; custom workflow wrappers calling REST directly (as shown in Section 3) can attach an optional `Idempotency-Key` as an extra safeguard.
2. **429 / 409 backoff & `unverified` terminal halt**: With `wait=true` (`pollIntervalSec` def `10s`, min `3s`; `maxWaitSec` def `900s`), HTTP `429` honors `Retry-After` (def `15s`, floor `5s`) and HTTP `409` backs off by `pollIntervalMs`. Reaching `status === "failed"` (auto-refunded on [lxmone.xyz](https://lxmone.xyz/)) or `status === "unverified"` halts polling immediately without re-submitting.
3. **Seedance reference handling**: Local `stdio` `resolveImageInput` reads local paths (`readFile`), accepts `https://` URLs and `data:` URIs, and invokes `ensureSeedancePromptTags` to auto-inject `@image1` bindings on Seedance 2.6 family prompts.

### Remote Streamable HTTP & SSRF Defense (`src/http.ts` & `src/ssrf.ts`)

- **Transport hardening (`src/http.ts`)**: Exposes `GET /health` and stateless `StreamableHTTPServerTransport` on `POST /mcp` with a sliding-window rate limiter (default `60` RPM) and `2 MiB` JSON body cap. Locks upstream via `fixedBaseUrl` (ignoring caller `base_url`), disables local file reads and `save_to_path`, and verifies the API key (`verifyRemoteApiKey`, 60s SHA-256 cache, max 500 entries) **before** any outbound DNS lookup.
- **IPv4/IPv6 BlockLists & DNS-rebinding defense (`src/ssrf.ts`)**: Rejects non-HTTP(S) schemes, embedded URL credentials, and blocked hostnames (`localhost`, `.local`, `.internal`, `.home.arpa`, `metadata.google.internal`, trailing-dot normalized). Separate IPv4 and IPv6 `net.BlockList`s block RFC1918, loopback, CGNAT/Alibaba IMDS (`100.64.0.0/10`), link-local/AWS-GCP-Azure IMDS (`169.254.0.0/16`), `::ffff:0:0/96`, NAT64 (`64:ff9b::/96`), ULA (`fc00::/7`), Teredo, and 6to4.
- **Pinned IP lookup & zero-auth redirects**: `resolveAndValidatePublicHost` checks every A/AAAA record, and `requestSingleHop` pins the validated IP via custom Node `lookup` to block DNS rebinding. External image fetches cap at `30 MB` / `30s`, reject non-image MIME types, follow `301`/`302`/`303`/`307`/`308` manually (max `3` hops, re-validating every target), and send **zero `Authorization` headers**.

---

## 6. Honest Trade-Offs: Choosing the Right Stack

- **Use `fal.ai`** for low-latency Western GPU inference, corporate card invoicing, and Flux/LoRA fine-tuning ecosystems.
- **Use `Replicate`** when deploying custom Cog Docker containers or private open-weight checkpoints.
- **Use `OpenRouter`** when your agent only routes LLM text and code completions without async media generation.
- **Use [lxmone.xyz](https://lxmone.xyz/) + `lxmone-mcp-server`** for one OpenAI-compatible API and zero-auth MCP pricing layer spanning live `seedance-2.6-flash`, `seedance-2.6-g`, `wan3.0-video`, `kling-4.5-preview`, `pixverse-v7`, `happywan`, `seedream-5.5`, `gpt-image-2.6`, `nano-banana-3`, `seed-tts-3.0`, and `seed-audio-1.5`—with pay-as-you-go on-chain USDT/USDC from `$2`, no mainland KYC, credits that never expire, and automatic refunds on failed jobs.

---

## Verification & Quick-Start Links

- **GitHub & MIT Skill**: [github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server) (`npx -y lxmone-mcp-server` · `npx skills add wyun100/lxmone-mcp-server`)
- **Official MCP Registry & Glama**: `io.github.wyun100/lxmone-mcp-server` · [glama.ai/mcp/servers/wyun100/lxmone-mcp-server](https://glama.ai/mcp/servers/wyun100/lxmone-mcp-server)
- **Live Pricing & Docs**: [lxmone.xyz/pricing](https://lxmone.xyz/pricing) · [lxmone.xyz/status](https://lxmone.xyz/status) · [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator) · [lxmone.xyz/docs/](https://lxmone.xyz/docs/)
