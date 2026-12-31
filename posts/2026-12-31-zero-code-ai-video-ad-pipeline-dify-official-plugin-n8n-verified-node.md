# Zero-Code AI Product Video Ad Pipelines: Pairing the Official Dify Marketplace Plugin & n8n Verified Node for Seedream 5.5 + Seedance 2.6

> Disclosure: I maintain [lxmone.xyz](https://lxmone.xyz/) and authored both the official Dify Marketplace plugin (`wyun100/lxmone_video_api`) and the n8n Verified Node (`n8n-nodes-lxmone`). Every model rate, live availability flag, npm weekly download figure, and node parameter below was verified against the live catalog (`GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en`) and both repositories on 2026-12-31.

![Zero-Code AI Product Video Ad Pipelines with Dify Official Plugin and n8n Verified Node](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-31/cover_devto_1000x420_en.png)

Wiring an AI video API into a no-code tool with raw HTTP Request nodes starts cleanly and breaks within an afternoon. Video renders take one to five minutes. A raw `POST /v1/videos` node times out, an auto-retry fires, and your account gets billed twice for the same SKU. Add a manual `Wait -> GET -> IF -> Loop` polling cluster, base64 image bloat, and cross-origin CDN redirect bugs, and your "zero-code" ad workflow turns into eight fragile plumbing nodes before you generate a single product clip.

That is why we shipped two dedicated integrations built on the same single-attempt submission and backoff-polling contract:

- **Official Dify Marketplace Plugin (`wyun100/lxmone_video_api` v0.1.0)**: Listed on the [Dify Marketplace](https://marketplace.dify.ai/plugin/wyun100/lxmone_video_api) ([source on GitHub](https://github.com/wyun100/dify-plugin-lxmone), MIT, Python 3.12, `minimum_dify_version: "1.0.0"`). Exposes four tools (`generate_image`, `generate_video`, `get_video_task`, `list_models_pricing`) for interactive creative studios and chat-driven marketing copilots.
- **n8n Verified Node (`n8n-nodes-lxmone` v0.1.4)**: Approved as an n8n Verified Node on 2026-12-29 ([source on GitHub](https://github.com/wyun100/n8n-nodes-lxmone), MIT, `"dependencies": {}`, Node `>=18.17.0`, `1,276` weekly npm downloads from 2026-12-23 to 2026-12-29 alongside `679` weekly downloads for `lxmone-mcp-server`). Exposes four resources and nine operations (`video`, `image`, `audio`, `catalog`) with `usableAsTool: true` for n8n AI Agents.

This guide documents how both integrations actually fit together in production: when to stay in Dify, when to hand off to n8n, exact YAML and JSON definitions matching the real plugins, live per-second USD bills of materials for `seedream-5.5` plus per-second official-relay video models, and four production failure modes that burn ad budgets if you ignore them.

---

## Architecture: Dify Studio vs n8n Batch Runner vs Pairing Both

Most marketing teams try to force one tool to do two opposite jobs: interactive creative iteration and unattended SKU batch rendering. Keeping those two stages separate makes every failure cheaper to debug.

![Two-Stage Zero-Code Architecture: Dify Creative Studio and n8n Verified Node Batch Runner](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-31/body_01_workflow_en.png)

| Dimension | Official Dify Marketplace Plugin (`wyun100/lxmone_video_api`) | n8n Verified Node (`n8n-nodes-lxmone@0.1.4`) | Paired Hybrid Pattern (Dify -> Webhook -> n8n) |
| --- | --- | --- | --- |
| **Primary job** | Interactive prompt studio & marketing copilot where humans inspect stills and refine copy | Headless Shopify, Airtable, Slack, or Form-triggered batch ad renderer | Humans approve the brief and `seedream-5.5` anchor URL in Dify; n8n renders 3 to 30 aspect-ratio variants unattended |
| **Exposed surface** | 4 tools: `generate_image`, `generate_video`, `get_video_task`, `list_models_pricing` | 4 resources / 9 ops: `video` (`generate`, `getTask`), `image` (`generate`, `edit`), `audio` (`generateSpeech`, `getAudioTask`, `generateMusic`), `catalog` (`listModels`, `getPricing`) | Dify calls `list_models_pricing` + `generate_image`, then POSTs approved URLs to an n8n Webhook running `image:edit` + `video:generate` |
| **Runtime footprint** | Python 3.12 Dify plugin (`256 MB` memory manifest, pinned outbound domain `lxmone.xyz`) | Zero runtime dependencies (`"dependencies": {}`, `peerDependencies: {"n8n-workflow": "*"}`), `usableAsTool: true` | Minimal ops overhead; both run cleanly on self-hosted or managed cloud instances |
| **Polling loop** | Built-in `wait_for_completion` (`max_wait_seconds` 10-600, default `180`), clean `timeout` + `task_id` handoff to `get_video_task` | Built-in `pollAsyncTask` (`waitForCompletion: true`, `pollIntervalSeconds` 3-60 def `8`, `maxWaitSeconds` 30-1800 def `600`), replacing 8-node Wait/Switch loops | Zero manual polling loops in either canvas |
| **Auth & SSRF guards** | `api_key` validated via `GET /v1/models`; host pinned to `https://lxmone.xyz`, `allow_redirects=False`, private/loopback refs blocked | `lxmoneApi` validated via `GET /v1/models` (hidden for `catalog`); `downloadBinarySafely` blocks private/loopback/metadata IPs and strips `Authorization` on CDN hops | Single pay-as-you-go key shared cleanly across both tools |

If a single media buyer generates five exploratory clips a day while chatting with an LLM, Dify alone is enough. Once a catalog hits twenty SKUs with three hooks per SKU, moving execution to n8n pays off immediately because you get `Split In Batches` pacing, binary MP4 downloads straight to Google Drive or Slack, and structured USD spend ledgers.

---

## Dify Workflow Block: Interactive Keyframe-to-Video Studio (YAML)

After installing `wyun100/lxmone_video_api` from the [Dify Marketplace](https://marketplace.dify.ai/plugin/wyun100/lxmone_video_api), paste your API key into the plugin credentials panel. Dify verifies the key immediately against `GET https://lxmone.xyz/v1/models` (which returns `HTTP 401` with `API_KEY_REQUIRED` when missing or invalid, preventing silent misconfigurations).

Inside a Dify Chatflow or Workflow, wire four tool steps in sequence: check live availability and USD pricing with `list_models_pricing` (zero auth), generate a locked vertical product still with `generate_image` (`seedream-5.5`), animate it with `generate_video` (`seedance-2.6-flash`), and wire a conditional `get_video_task` fallback branch if a long render returns `status: "timeout"`.

```yaml
# Dify Workflow Tool Configuration for wyun100/lxmone_video_api (v0.1.0)
plugin_id: wyun100/lxmone_video_api
workflow_name: product_ad_studio_seedream55_seedance26
steps:
  - id: check_catalog
    tool: list_models_pricing
    parameters:
      category: video
      search: seedance-2.6
      limit: 10

  - id: generate_product_anchor
    tool: generate_image
    parameters:
      model: seedream-5.5
      prompt: >
        Vertical 9:16 tabletop studio photograph of a matte olive travel espresso
        maker on warm travertine stone, crisp morning window rim light, natural
        condensation on ceramic cup, sharp brand label, 50mm macro lens
      size: 1024x1536
      n: 1

  - id: animate_product_ad
    tool: generate_video
    parameters:
      model: seedance-2.6-flash
      prompt: >
        Slow handheld push-in toward the espresso maker as dark crema pours into
        the ceramic cup, subtle steam rising in sunlit dust motes, locked product
        silhouette, clean commercial pacing
      seconds: 5
      resolution: 720p
      aspect_ratio: "9:16"
      reference_image_url: "{{generate_product_anchor.image_url}}"
      generate_audio: false
      wait_for_completion: true
      max_wait_seconds: 180

  - id: resume_if_timeout
    condition: "{{animate_product_ad.status == 'timeout'}}"
    tool: get_video_task
    parameters:
      task_id: "{{animate_product_ad.task_id}}"
      wait_for_completion: true
      max_wait_seconds: 120
```

Three implementation details in `provider/client.py` save you from subtle prompt and billing bugs:

1. **Automatic `@image1` injection**: Whenever you pass `reference_image_url` to a Seedance 2.6 family model, `provider/client.py` checks your prompt and automatically prepends `@image1` if it is missing so the video model actually binds to your `seedream-5.5` keyframe.
2. **At-most-once video submission**: `generate_video` attaches a fresh `Idempotency-Key: dify-<uuid>` header and sends a single `POST /v1/videos` request. It never auto-resubmits on network errors or socket timeouts.
3. **Clean timeout handoff**: Polling runs every 5 seconds with exponential backoff capped at 30 seconds on HTTP `429`, `409`, and `5xx`. If `max_wait_seconds` expires while a job is still rendering, the tool returns `status: "timeout"` plus the exact `task_id` so `get_video_task` resumes polling without spending another cent.

---

## n8n Verified Node Workflow: Headless Product-to-Ad Batch Runner (JSON)

Install `n8n-nodes-lxmone` from **Settings -> Community Nodes** (verified by n8n, zero external npm dependencies). Create one `lxmoneApi` credential with `baseUrl` kept at `https://lxmone.xyz`. Notice that the `catalog` resource hides credentials completely because `GET /api/v1/docs/model-catalog?lang=en` requires zero authentication.

The repository ships four complete templates under `templates/` (not `workflows/`):

- `templates/01-faceless-shorts-30s-flat-rate-factory.json`
- `templates/02-product-photo-to-3-tiktok-ugc-ads.json` (17 functional nodes: Form Trigger -> HTTPS pre-flight `IF` -> `catalog:getPricing` -> `gpt-6.2-sol` 3-angle planner -> `Split In Batches` size 1 -> `image:edit` `seedream-5.5` `9:16` -> dual-anchor `[product_photo_url, scene_image_url]` -> `video:generate` -> status guard -> USD ledger)
- `templates/03-multi-shot-short-drama-continuity-pipeline.json`
- `templates/04-daily-reddit-to-shorts-auto-factory-cloud-native.json`

Below is a stripped-down, directly importable 6-node production workflow JSON wired specifically for the **per-second official-relay path** (`seedream-5.5` `image:edit` -> `seedance-2.6-flash` `video:generate`) with `retryOnFail: false`, deterministic `idempotencyKey`, built-in async polling, binary MP4 download, and a strict post-render status guard.

```json
{
  "name": "Zero-Code Product Photo to Seedream 5.5 + Seedance 2.6 Ad Pipeline",
  "nodes": [
    {
      "id": "ad-webhook-trigger",
      "name": "Ad Brief Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [160, 240],
      "parameters": {
        "httpMethod": "POST",
        "path": "lxmone-product-ad",
        "responseMode": "lastNode",
        "options": {}
      }
    },
    {
      "id": "ad-https-check",
      "name": "Validate Public HTTPS Product URL",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [400, 240],
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": false,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "cond-https-prefix",
              "leftValue": "={{ String($json.body.product_photo_url || '').trim() }}",
              "rightValue": "https://",
              "operator": {
                "type": "string",
                "operation": "startsWith"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    },
    {
      "id": "ad-catalog-pricing",
      "name": "Check Live Video Rate (Zero Auth)",
      "type": "n8n-nodes-lxmone.lxmone",
      "typeVersion": 1,
      "position": [640, 160],
      "parameters": {
        "resource": "catalog",
        "operation": "getPricing",
        "additionalOptions": {
          "purpose": "video",
          "model": "seedance-2.6-flash"
        }
      }
    },
    {
      "id": "ad-seedream-edit",
      "name": "Render 9:16 Scene Anchor (Seedream 5.5)",
      "type": "n8n-nodes-lxmone.lxmone",
      "typeVersion": 1,
      "position": [880, 160],
      "retryOnFail": false,
      "credentials": {
        "lxmoneApi": {
          "id": "LXMONE_API_CREDENTIAL",
          "name": "lxmone.xyz API"
        }
      },
      "parameters": {
        "resource": "image",
        "operation": "edit",
        "model": "seedream-5.5",
        "prompt": "={{ $('Ad Brief Webhook').item.json.body.scene_prompt }}",
        "additionalOptions": {
          "size": "9:16",
          "sourceImages": "={{ $('Ad Brief Webhook').item.json.body.product_photo_url }}",
          "downloadBinary": false
        }
      }
    },
    {
      "id": "ad-seedance-video",
      "name": "Animate 5s 720p Ad (Seedance 2.6 Flash)",
      "type": "n8n-nodes-lxmone.lxmone",
      "typeVersion": 1,
      "position": [1140, 160],
      "retryOnFail": false,
      "credentials": {
        "lxmoneApi": {
          "id": "LXMONE_API_CREDENTIAL",
          "name": "lxmone.xyz API"
        }
      },
      "parameters": {
        "resource": "video",
        "operation": "generate",
        "model": "seedance-2.6-flash",
        "prompt": "={{ $('Ad Brief Webhook').item.json.body.motion_prompt }}",
        "additionalOptions": {
          "aspectRatio": "9:16",
          "resolution": "720p",
          "duration": 5,
          "referenceImages": "={{ [$('Ad Brief Webhook').item.json.body.product_photo_url, $json.image_url].filter(Boolean).join(',') }}",
          "idempotencyKey": "={{ 'ad-' + $execution.id + '-' + ($('Ad Brief Webhook').item.json.body.sku || 'item') }}",
          "waitForCompletion": true,
          "pollIntervalSeconds": 8,
          "maxWaitSeconds": 600,
          "downloadBinary": true,
          "binaryPropertyName": "video"
        }
      }
    },
    {
      "id": "ad-status-guard",
      "name": "Verify Completed Status",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [1400, 160],
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "cond-completed",
              "leftValue": "={{ $json.status }}",
              "rightValue": "completed",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    }
  ],
  "connections": {
    "Ad Brief Webhook": {
      "main": [[{ "node": "Validate Public HTTPS Product URL", "type": "main", "index": 0 }]]
    },
    "Validate Public HTTPS Product URL": {
      "main": [[{ "node": "Check Live Video Rate (Zero Auth)", "type": "main", "index": 0 }], []]
    },
    "Check Live Video Rate (Zero Auth)": {
      "main": [[{ "node": "Render 9:16 Scene Anchor (Seedream 5.5)", "type": "main", "index": 0 }]]
    },
    "Render 9:16 Scene Anchor (Seedream 5.5)": {
      "main": [[{ "node": "Animate 5s 720p Ad (Seedance 2.6 Flash)", "type": "main", "index": 0 }]]
    },
    "Animate 5s 720p Ad (Seedance 2.6 Flash)": {
      "main": [[{ "node": "Verify Completed Status", "type": "main", "index": 0 }]]
    }
  }
}
```

Notice the dual-anchor handoff inside `Animate 5s 720p Ad (Seedance 2.6 Flash)`: `referenceImages` passes both the original clean product photo URL and the `seedream-5.5` edited 9:16 scene URL as a comma-separated string. Keeping both anchors locks the product logo geometry while letting `seedance-2.6-flash` drive camera motion and lighting naturally. When you need voiceover or background audio in the same workflow, append the `audio` resource (`generateSpeech` with `gemini-3.8-flash-tts`, which wraps 24kHz PCM in a 44-byte RIFF/WAV header automatically, or `seed-tts-3.0` / `seed-audio-1.5`; `generateMusic` with `suno-v5.5` or `minimax-music-3` on a 600s zero-retry request).

---

## Live Per-Second USD Bill of Materials (Verified 2026-12-31)

Before picking a model for paid ad traffic, query `GET https://lxmone.xyz/api/v1/docs/model-catalog?lang=en` (200 live models, `HTTP 200`, zero auth) or inspect [lxmone.xyz/pricing](https://lxmone.xyz/pricing) and [lxmone.xyz/status](https://lxmone.xyz/status).

> Live availability callout (2026-12-31): During our 2026-12-31 live catalog check, `seedance-2.6` reports `available: false` (catalog value rates: `$0.0618/s` 720p, `$0.0838/s` 1080p, `$0.1148/s` 4K). Both **`seedance-2.6-flash`** (`480p`/`720p`/`1080p`) and **`seedance-2.6-g`** (`720p`/`1080p`/`4K`) report `available: true` as live official-relay lines right now. Wiring the zero-auth `catalog` node ahead of batch execution catches availability shifts before a run starts.

![Verified Per-Second USD Bill of Materials and Zero-Code Quickstart](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-31/body_03_detail_en.png)

### Live Keyframe & Product Image Models (`openai-images`, all `available: true`)

| Image Model | Live Rate (USD) | Capabilities Verified on 2026-12-31 |
| --- | --- | --- |
| `seedream-5.5` | `$0.0264 / image` | 1080p (1K) & 2K, 6 ratios (`1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `21:9`), up to 9 reference images, `async_supported: true` |
| `nano-banana-3` | `$0.0441 / image` | Native 1K/2K/4K/8K, 14 aspect ratios, RGBA transparency, lossless upscaling & multi-image editing |
| `gpt-image-2.6` | `$0.0044 / image` | OpenAI-compatible text-to-image & reference editing with auto 1K/2K/4K aspect normalization |

### Live Per-Second Official-Relay Video Models (Primary Production Path)

| Video Model | Live `available` | Duration | Ref Limits / Audio Output | Live Per-Second USD Rate | 5s Clip | 10s Clip |
| --- | --- | --- | --- | --- | --- | --- |
| `seedance-2.6-flash` | `true` | 4-30s (def 5s) | 10 img / 5 vid / 5 aud (`<=20`), first/last frames; `audio_output: false` | 480p `$0.0398` · 720p `$0.0486` (`$0.0552` w/ ref vid) · 1080p `$0.0993` (`$0.1214` w/ ref vid) | 480p `$0.1990` · 720p `$0.2430` (`$0.2760` ref vid) · 1080p `$0.4965` (`$0.6070` ref vid) | 480p `$0.3980` · 720p `$0.4860` (`$0.5520`) · 1080p `$0.9930` (`$1.2140`) |
| `seedance-2.6` | `false` (check live catalog) | 4-30s (def 5s) | 30 img / 10 vid / 10 aud (`<=50`, HTTPS URLs, no explicit first/last fields); `audio_output: true` | 720p `$0.0618` · 1080p `$0.0838` · 4K `$0.1148` | 720p `$0.3090` · 1080p `$0.4190` · 4K `$0.5740` | 720p `$0.6180` · 1080p `$0.8380` · 4K `$1.1480` |
| `seedance-2.6-g` | `true` | 4-30s (def 5s) | 30 img / 10 vid / 10 aud (`<=50`), first/last frames, extend/edit; `audio_output: false` | 720p `$0.0993` (`$0.1214` ref vid) · 1080p `$0.4302` (`$0.5405`) · 4K `$0.6618` (`$0.8382`) | 720p `$0.4965` · 1080p `$2.1510` · 4K `$3.3090` | 720p `$0.9930` · 1080p `$4.3020` · 4K `$6.6180` |
| `wan3.0-video` | `true` | 4-30s (def 5s) | 10 img / 5 vid / 5 aud (`<=20`), first/last frames; billed output/s + ref vid/s; `audio_output: false` | 480p `$0.0332` · 720p `$0.0573` · 1080p `$0.0773` | 480p `$0.1660` · 720p `$0.2865` · 1080p `$0.3865` | 480p `$0.3320` · 720p `$0.5730` · 1080p `$0.7730` |
| `kling-4.5-preview` | `true` | **10-45s** (min 10s) | Up to 2 public HTTP(S) imgs (first/last frame; no ref vid/aud/base64); `audio_output: false` | 480p `$0.0552` · 1080p `$0.1214` | N/A (min 10s) | 480p `$0.5520` · 1080p `$1.2140` |
| `pixverse-v7` | `true` | 4-60s (def 5s) | Up to 30 img / 5 ref vid (3-30s ea, `<=30s` total) / 5 aud (`<=40`, HTTPS); `audio_output: true` | 480p `$0.0552` · 720p `$0.0773` · 1080p `$0.1059` · 2K `$0.1500` | 480p `$0.2760` · 720p `$0.3865` · 1080p `$0.5295` · 2K `$0.7500` | 480p `$0.5520` · 720p `$0.7730` · 1080p `$1.0590` · 2K `$1.5000` |
| `happywan` | `true` | 4-45s (def 5s) | 50 img / 10 vid / 10 aud (`<=70`), first/last frames; `audio_output: false` | 480p `$0.0398` · 720p `$0.0552` · 1080p `$0.1059` | 480p `$0.1990` · 720p `$0.2760` · 1080p `$0.5295` | 480p `$0.3980` · 720p `$0.5520` · 1080p `$1.0590` |

### Exact USD Bill of Materials for Three Real Ad Packs

| Production Scenario | Exact Line Items | Total Pack USD | Per-Variant USD |
| --- | --- | --- | --- |
| **Scenario A: Rapid 3-Variant TikTok/Reels Test (720p, live)** | `3 x seedream-5.5` (`$0.0792`) + `3 x 5s 720p seedance-2.6-flash` (`3 x $0.2430 = $0.7290`) | **`$0.8082`** | **`$0.2694`** |
| **Scenario B1: 1080p Hero Ad Pack (live `seedance-2.6-flash`)** | `3 x seedream-5.5` (`$0.0792`) + `3 x 5s 1080p seedance-2.6-flash` (`3 x $0.4965 = $1.4895`) | **`$1.5687`** | **`$0.5229`** |
| **Scenario B2: 1080p Budget Alt (live `wan3.0-video`)** | `3 x seedream-5.5` (`$0.0792`) + `3 x 5s 1080p wan3.0-video` (`3 x $0.3865 = $1.1595`) | **`$1.2387`** | **`$0.4129`** |
| **Scenario B3: 1080p Value Line (`seedance-2.6`, when online)** | `3 x seedream-5.5` (`$0.0792`) + `3 x 5s 1080p seedance-2.6` (`3 x $0.4190 = $1.2570`) | **`$1.3362`** | **`$0.4454`** |
| **Scenario C1: 4K Flagship Commercial (live `seedance-2.6-g`)** | `2 x seedream-5.5` (`$0.0528`) + `1 x 10s 4K seedance-2.6-g` (`$6.6180`) | **`$6.6708`** | `$6.6708` |
| **Scenario C2: 4K Value Line (`seedance-2.6`, when online)** | `2 x seedream-5.5` (`$0.0528`) + `1 x 10s 4K seedance-2.6` (`$1.1480`) | **`$1.2008`** | `$1.2008` |

You can model custom clip lengths, aspect ratios, and reference-video surcharges interactively in the [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator).

---

## 4 Real Production Failure Modes (and How the Plugins Prevent Them)

Most tutorials stop right after a single happy-path render. Real e-commerce batch runs hit four predictable failure modes during their first week.

![Why the Official Dify Plugin and n8n Verified Node Beat Raw HTTP Request Loops](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-31/body_02_benchmark_en.png)

### 1. HTTP Webhook Timeouts vs Built-In Async Polling

Standard reverse proxies (Cloudflare, Nginx, API gateways) kill synchronous HTTP calls after 60 to 120 seconds. If you call a video API through a generic HTTP Request node and try to hold the connection open, or chain eight manual `Wait -> GET -> IF` nodes in n8n, execution timeouts leave orphaned GPU renders behind.

**Fix baked into both integrations**:
- In `n8n-nodes-lxmone`, `video:generate` runs `pollAsyncTask` inside the node with `waitForCompletion: true`, `pollIntervalSeconds: 8`, and `maxWaitSeconds: 600` (configurable up to 1800s). That single node replaces the entire 8-node polling cluster.
- In Dify `wyun100/lxmone_video_api`, `generate_video` defaults to `max_wait_seconds: 180` so chat UIs stay responsive. If a heavy 1080p or 4K job exceeds that window, it stops polling cleanly and emits `status: "timeout"` with the exact `task_id` so `get_video_task` picks up where it left off.

### 2. Passing `seedream-5.5` HTTPS Image URLs Without Base64 Bloat

Converting 2K product keyframes into base64 data URIs looks convenient until an n8n `Split In Batches` loop crashes on memory limits or hits a provider that rejects inline base64 payloads outright.

**Fix baked into both integrations**:
- In `n8n-nodes-lxmone`, `lxmoneHelpers.ts` maintains `URL_ONLY_REFERENCE_MODELS`, rejecting base64/data URIs up front for models that require public HTTPS references (`kling-4.5-preview`, `pixverse-v7`, `happywan`, and flat-rate lines) before any credit is charged.
- Keep `downloadBinary: false` on the `seedream-5.5` keyframe node (and note that Dify's `generate_image` requests `response_format: "url"` automatically). Pass the returned HTTPS URL straight into `referenceImages` or `reference_image_url`. If your source product photo lives as a local binary attachment from Shopify or Google Drive, n8n's `image:edit` node handles zero-dependency RFC 7578 multipart upload via `inputBinaryProperties` and hands back a clean hosted HTTPS URL for the downstream video step.

### 3. HTTP 429 `Retry-After` & 409 Lock Handling Without Double Billing

Turning on n8n's built-in **Retry On Fail** toggle on a billable `POST /v1/videos` node is the most common way to double-bill an account. If the gateway returns `504` after the upstream worker already queued the render, an automatic node retry submits a brand-new paid job.

**Fix baked into both integrations**:
- **Single-attempt POST**: Both `submitSingleAttempt` in n8n (with `retryOnFail: false` on every billable template node) and `provider/client.py` in Dify send `POST /v1/videos` once with an `Idempotency-Key` and never auto-resubmit on network errors.
- **Smart poll backoff**: Polling honors HTTP `429` `Retry-After` headers (minimum 5s, default 15s in n8n; exponential backoff capped at 30s in Dify) and backs off cleanly on HTTP `409` worker locks.
- **Terminal state halts**: On `failed` or `unverified` responses, `pollAsyncTask` halts immediately and sets `needs_manual_review: true`, `do_not_retry_blindly: true`, and `safe_to_retry: false`. Your downstream `IF` node routes `failed` to `FAILED_REFUNDED` and `unverified` to `MANUAL_VERIFY_REQUIRED` instead of burning credits in a blind retry loop.

### 4. Why Per-Second Official-Relay Lines Beat Flat-Rate Queues for Ad Batches

Flat-rate queue models look cheap on a landing page, so teams often default to them when setting up their first workflow. Under real e-commerce campaign traffic (rendering 30 vertical variants before a Friday launch), flat-rate queues introduce unpredictable wait spikes, stricter reference-image restrictions (such as missing last-frame or audio controls), and higher timeout rates during peak hours.

**Fix**: Default production ad workflows to **per-second official-relay lines** (`seedance-2.6-flash` for high-speed 720p/1080p testing, `wan3.0-video` for budget 1080p batches, `pixverse-v7` when you need native audio or up to 60s clips, and `seedance-2.6-g` for live 4K commercial renders). You pay strictly for the exact seconds generated, keep full reference-frame control, and receive automatic refunds if a render fails.

---

## Honest Trade-Offs: When to Use Another Platform

No single API platform fits every team. Pick the stack that matches your billing, compliance, and model-hosting requirements:

- **Use `fal.ai`** if your organization requires corporate credit card invoicing, SOC 2 compliance documentation, or custom Flux LoRA fine-tuning pipelines.
- **Use `Replicate`** if you need to deploy custom Cog Docker containers or serve private open-weight video model forks.
- **Use `OpenRouter`** if your automation stack only routes LLM text completions and does not require async video or image generation.
- **Use [lxmone.xyz](https://lxmone.xyz/)** if you want one OpenAI-compatible API covering `seedream-5.5`, `seedance-2.6-flash`, `seedance-2.6-g`, `wan3.0-video`, `kling-4.5-preview`, `pixverse-v7`, and TTS/music models wired directly into the official Dify Marketplace plugin and n8n Verified Node, with pay-as-you-go USDT/USDC top-ups starting from `$2`, no monthly subscription fees, credits that never expire, and automatic credit refunds on failed jobs.

---

## Verification & Quick-Start Links

- **Official Dify Marketplace Plugin**: [marketplace.dify.ai/plugin/wyun100/lxmone_video_api](https://marketplace.dify.ai/plugin/wyun100/lxmone_video_api) ([GitHub source](https://github.com/wyun100/dify-plugin-lxmone))
- **n8n Verified Node (`n8n-nodes-lxmone@0.1.4`)**: [github.com/wyun100/n8n-nodes-lxmone](https://github.com/wyun100/n8n-nodes-lxmone) (install via **Settings -> Community Nodes**)
- **API Documentation**: [lxmone.xyz/docs/](https://lxmone.xyz/docs/)
- **Live Pricing & Status**: [lxmone.xyz/pricing](https://lxmone.xyz/pricing) · [lxmone.xyz/status](https://lxmone.xyz/status) · [AI Video API Cost Calculator](https://lxmone.xyz/tools/ai-video-api-cost-calculator)
