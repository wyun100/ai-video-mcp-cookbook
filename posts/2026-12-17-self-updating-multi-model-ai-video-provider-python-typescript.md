If you have ever maintained an open-source AI video tool, you already know the most frustrating maintenance loop in generative media: **your hardcoded model list rots every two weeks.**

A new Seedance 2.5 tier drops, an older video checkpoint gets paused for upstream capacity maintenance, or a new high-concurrency route switches from `/v1/videos` to `/v1/videos/generations` with `duration_seconds` instead of `duration`. Suddenly, every user running your app hits `400 Bad Request` or `404 Model Not Found`, and maintainers are stuck cutting hotfix releases just to edit a JSON dropdown.

Over the past week, while integrating an opt-in multi-model video and image provider layer across real open-source ecosystems — including merged PRs in **[Comfy-Org/ComfyUI-Manager#3680](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3680)**, **[xuanyustudio/LocalMiniDrama#102](https://github.com/xuanyustudio/LocalMiniDrama/pull/102)** (Node.js + Vue short-drama studio), and **[myccarl/ai-shortVideo-pipeline#21](https://github.com/myccarl/ai-shortVideo-pipeline/pull/21)** (Python FastAPI + L3 visual capability registry) — four concrete engineering patterns kept surfacing during code review.

This guide documents the exact **Python (`httpx`) and TypeScript (`fetch` + `FormData`) architecture** that solved all four problems cleanly, without breaking existing defaults or shipping brittle hardcoded model arrays.

![4-Stage Multi-Model AI Video Provider Blueprint](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-17/body_01_workflow_en.png)

---

## 1. Never Hardcode Expiring Model Dropdowns — Sync a Zero-Auth Live Catalog

The first review question every conscientious maintainer asks when you add a multi-model gateway is: *"What happens next month when a model is added or taken offline?"*

Hardcoding an immutable array of model strings guarantees silent drift. Instead, expose a lightweight, **zero-authentication catalog fetcher** that queries a public availability endpoint and filters strictly to `available === true` and the target `purpose` (`video`, `image`, or `language`).

On `lxmone.xyz`, the read-only endpoint `GET https://lxmone.xyz/api/v1/docs/model-catalog` requires no API key, so UI dropdowns, Studio canvases, and CLI commands like `list-models` can populate live options before a user even pastes their credentials.

### Python (`httpx` async helper)

```python
from typing import Any
from urllib.parse import urlsplit
import httpx

def catalog_url_from_base(base_url: str = "https://lxmone.xyz/v1") -> str:
    parts = urlsplit(base_url.strip().rstrip("/"))
    if parts.scheme.lower() != "https" or not parts.hostname or parts.username or parts.password:
        raise ValueError(f"Expected clean https:// base_url, got: {base_url}")
    return f"{parts.scheme}://{parts.netloc}/api/v1/docs/model-catalog"

async def fetch_live_models(
    *,
    purpose: str | None = None,
    base_url: str = "https://lxmone.xyz/v1",
    timeout_sec: float = 15.0,
) -> list[dict[str, Any]]:
    """Return only currently available models; never send Authorization headers."""
    url = catalog_url_from_base(base_url)
    target_purpose = purpose.strip().lower() if purpose else None

    async with httpx.AsyncClient(timeout=timeout_sec) as client:
        resp = await client.get(url)
        resp.raise_for_status()
        body = resp.json()

    rows = body.get("data", {}).get("models") if isinstance(body.get("data"), dict) else (body.get("models") or body.get("data") or [])
    active: list[dict[str, Any]] = []
    for row in rows:
        if not isinstance(row, dict) or row.get("available") is not True:
            continue
        if target_purpose and str(row.get("purpose", "")).strip().lower() != target_purpose:
            continue
        model_id = row.get("id") or row.get("model")
        if isinstance(model_id, str) and model_id.strip():
            active.append(row)
    return active
```

### TypeScript (Node 22+ native `fetch` with strict origin check)

```ts
const OFFICIAL_ORIGINS = new Set(["https://lxmone.xyz", "https://www.lxmone.xyz"]);

export interface LiveCatalogModel {
  id: string;
  purpose: "video" | "image" | "language";
  available: boolean;
  name?: string;
}

export async function fetchLiveVideoModels(
  baseUrl = "https://lxmone.xyz/v1",
  signal?: AbortSignal,
): Promise<LiveCatalogModel[]> {
  const parsed = new URL(baseUrl);
  if (
    !OFFICIAL_ORIGINS.has(parsed.origin) ||
    parsed.pathname.replace(/\/+$/, "") !== "/v1" ||
    parsed.username ||
    parsed.password
  ) {
    throw new Error("Base URL must be an official https://lxmone.xyz/v1 address.");
  }

  const res = await fetch(`${parsed.origin}/api/v1/docs/model-catalog`, {
    method: "GET",
    redirect: "error",
    signal,
  });
  if (!res.ok) throw new Error(`Catalog fetch failed with HTTP ${res.status}`);

  const payload = (await res.json()) as Record<string, unknown>;
  const dataObj = payload.data as Record<string, unknown> | unknown[] | undefined;
  const rows = Array.isArray(dataObj)
    ? dataObj
    : Array.isArray((dataObj as Record<string, unknown> | undefined)?.models)
      ? ((dataObj as Record<string, unknown>).models as unknown[])
      : Array.isArray(payload.models)
        ? (payload.models as unknown[])
        : [];

  return rows.filter((item): item is LiveCatalogModel => {
    if (!item || typeof item !== "object" || Array.isArray(item)) return false;
    const row = item as Record<string, unknown>;
    return (
      row.available === true &&
      String(row.purpose ?? "").toLowerCase() === "video" &&
      typeof row.id === "string" &&
      row.id.trim().length > 0
    );
  });
}
```

Why this matters in practice: the moment a retired checkpoint flips to `"available": false`, your UI stops showing it and your CLI refuses to submit dead jobs — with **zero code changes or hotfix PRs**.

---

## 2. Normalize Incompatible Multimodal Video & Image Schemas in One Pure Router

Even behind a unified API gateway, different model families enforce fundamentally different input contracts. Mixing up `duration` vs `seconds` vs `duration_seconds`, or forgetting to strip the `data:image/png;base64,` prefix for raw base64 `assets`, causes avoidable `422` failures.

Isolate protocol translation into a **pure, side-effect-free builder function** so every variant can be unit-tested in milliseconds without network calls:

| Model Family | Live Example IDs | Endpoint | Key Payload Rules |
|---|---|---|---|
| **Seedance 2.5 (Native Assets)** | `seedance2.5-720s`, `seedance2.5-480s`, `seedance2.5-720c` | `POST /v1/videos` | Requires `>=1` visual ref in `assets: [{"category": "image", "data_base64": raw_b64}]` (or `"url"`), uses `size` for aspect ratio (`"9:16"`), auto-ensure `@image1` in prompt, duration `4-15s`. |
| **Seedance 2.0 & Wan 3.0** | `seedance-2.0-fast`, `seedance-2.0`, `wan3.0-video` | `POST /v1/videos` | Supports both T2V and I2V (`first_frame` / `last_frame` / `reference_images`), `duration`, `aspect_ratio`, `resolution`. |
| **MiniMax H3** | `minimax-h3-8s`, `minimax-h3-15s`, `minimax-h3-30s` | `POST /v1/videos` | Uses `seconds` (not `duration`), `aspect_ratio`, `resolution`, and `generate_audio: true|false` for synchronized foley/ambience. |
| **Protocol B (High-Concurrency)** | `seedance-2-0-fast-hc`, `seedance-2-5-hc`, `minimax-h3-b` | `POST /v1/videos/generations` | Uses `duration_seconds` while polling the same `GET /v1/videos/{task_id}` status path. |
| **Image Generation & Editing** | `gpt-image-2`, `seedream-5.0-pro`, `nano-banana-3` | `POST /v1/images/generations` & `/v1/images/edits` | JSON body when zero references; **automatically switch to `multipart/form-data`** with `image[]` binary files whenever character or product references are attached. |

### Pure Protocol Builder (Python)

```python
import base64
import re
from typing import Any

PROTOCOL_B_EXACT = {"minimax-h3-b", "minimax-h3-c"}
AT_IMAGE_RE = re.compile(r"@image\d+\b", re.IGNORECASE)

def build_video_request(
    *,
    base_url: str,
    model_id: str,
    prompt: str,
    duration: int,
    aspect_ratio: str = "9:16",
    resolution: str = "720p",
    generate_audio: bool = False,
    image_paths: list[str] | None = None,
) -> tuple[str, dict[str, Any]]:
    base = base_url.rstrip("/")
    lower = model_id.strip().lower()
    paths = image_paths or []

    # 1. Seedance 2.5 native assets (raw base64 + @image1 binding)
    if lower.startswith(("seedance2.5", "seedance-2.5")):
        if not paths:
            raise ValueError(f"{model_id} requires at least one reference image")
        assets = []
        for p in paths:
            with open(p, "rb") as f:
                assets.append({"category": "image", "data_base64": base64.b64encode(f.read()).decode("ascii")})
        final_prompt = prompt.strip()
        if not AT_IMAGE_RE.search(final_prompt):
            final_prompt = f"@image1 {final_prompt}"
        return f"{base}/videos", {
            "model": model_id,
            "prompt": final_prompt,
            "duration": duration,
            "size": aspect_ratio,
            "assets": assets,
        }

    def as_data_uri(path: str) -> str:
        with open(path, "rb") as f:
            return "data:image/png;base64," + base64.b64encode(f.read()).decode("ascii")

    # 2. Protocol B (-hc / -b / -c)
    if lower.endswith("-hc") or lower in PROTOCOL_B_EXACT:
        body: dict[str, Any] = {
            "model": model_id,
            "prompt": prompt,
            "duration_seconds": duration,
            "aspect_ratio": aspect_ratio,
            "resolution": resolution,
        }
        if paths:
            body["first_frame"] = as_data_uri(paths[0])
        return f"{base}/videos/generations", body

    # 3. MiniMax H3 (seconds + native audio flag)
    if lower.startswith("minimax-h3"):
        body = {
            "model": model_id,
            "prompt": prompt,
            "seconds": duration,
            "aspect_ratio": aspect_ratio,
            "resolution": resolution,
            "generate_audio": generate_audio,
        }
        if paths:
            body["first_frame"] = as_data_uri(paths[0])
        return f"{base}/videos", body

    # 4. Standard /v1/videos (Seedance 2.0, Wan 3.0, etc.)
    body = {
        "model": model_id,
        "prompt": prompt,
        "duration": duration,
        "aspect_ratio": aspect_ratio,
        "resolution": resolution,
    }
    if paths:
        body["first_frame"] = as_data_uri(paths[0])
        if len(paths) > 1:
            body["reference_images"] = [as_data_uri(p) for p in paths[1:]]
    return f"{base}/videos", body
```

Notice the subtle multipart trap on the image side too: when calling `POST /v1/images/edits` with `FormData` (TypeScript) or `files=[("image[]", ...)]` (Python `httpx`), **never manually set `Content-Type: application/json`** — pass only the `Authorization: Bearer ...` header so the HTTP client generates the proper `multipart/form-data; boundary=...` header.

![Naive Hardcoded Adapter vs Self-Updating Provider Layer](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-17/body_02_benchmark_en.png)

---

## 3. Receipt-Based Resume: Eliminate Double-Billing on Network Glitches

Video generation takes 45 to 240 seconds. If your client receives HTTP 200 with `{"id": "vid_abc123"}` and then hits a transient `502 Bad Gateway` or local Wi-Fi drop during polling, naive retry middleware will re-submit `POST /v1/videos` — **charging the user twice for the same shot** (and if you have a fallback provider chain, silently switching providers also double-bills!).

The clean fix we shipped in `ai-shortVideo-pipeline` and adopted across native video pipelines is a **3-step atomic sidecar receipt**:

1. **Fingerprint the canonical request** (`SHA-256` over `model`, `prompt`, `duration`, `aspect_ratio`, `resolution`, `generate_audio`, and sorted reference paths).
2. **Persist `<output_path>.wanyou.json` immediately after `POST` returns `task_id`** (written via `.tmp` + `os.replace` so crashes never corrupt JSON):
   ```json
   {
     "provider": "wanyou",
     "model": "seedance2.5-720s",
     "task_id": "vid_abc123",
     "poll_url": "https://lxmone.xyz/v1/videos/vid_abc123",
     "request_fingerprint": "e3b0c442...",
     "status": "submitted"
   }
   ```
3. **Separate pre-submit errors from post-submit errors**:
   - Validation errors before `POST` (invalid duration, missing reference image for Seedance 2.5) raise a `ProviderSpecError` immediately with zero billing.
   - Any poll/download error *after* `task_id` is saved writes `last_error` to the receipt and raises `ProviderPendingError`, telling orchestrators **do not fall back to another paid provider**. When the user re-runs the job with the same request fingerprint, the adapter loads the saved `task_id`, skips `POST`, and jumps straight back to `GET /v1/videos/{task_id}`.

---

## 4. Enforce Strict SSRF & Bearer-Token Boundaries on Media Downloads

The fourth production pitfall surfaced repeatedly in security-conscious open-source reviews: **video endpoints return either an external signed CDN URL (`metadata.direct_url`) or an authenticated API stream (`/v1/videos/{id}/content`).**

Two bugs happen constantly when developers skip download hardening:
- **API Key Leakage**: Passing the API client's default `headers={"Authorization": "Bearer ..."}` to `client.get(direct_url)` leaks the user's API key straight into third-party object-storage access logs.
- **SSRF / Corrupt Output**: Blindly following redirects or saving HTML error pages to `.mp4` breaks downstream `ffmpeg` concat stages.

Apply three lightweight invariants on every download:

1. **Origin-scoped auth**: Attach `Authorization: Bearer <key>` **only** when the parsed URL's `(scheme, hostname, port)` matches your configured API origin AND its path starts with `/v1/videos/`. Strip all auth headers on external CDN URLs and on any `301/302/307/308` redirect hop.
2. **Public HTTPS host check**: Reject non-`https://` schemes, embedded URL credentials (`user:pass@host`), `localhost`, `.local`/`.internal` suffixes, and non-global IP literals (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`). *(Tip for developers running Clash/sing-box proxy tools in fake-IP mode: provide an explicit opt-in boolean flag to allow DNS responses in `198.18.0.0/15` while still blocking literal private IP URLs.)*
3. **Verify MP4 `ftyp` magic bytes + atomic write**: Before renaming `.part` to `.mp4`, verify `content[4:8] == b"ftyp"` (or scan ISO-BMFF boxes) so a truncated gateway error page never poisons your asset cache.

![Open-Source Ecosystem & Maintenance Overhead Blueprint](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-17/body_03_detail_en.png)

---

## Putting It Into Practice Today

All four patterns above are open-source and available to inspect, copy, or run directly:

- **ComfyUI Official Manager & Registry**: Search `WanYou` inside ComfyUI-Manager or run `comfy node install comfyui-wanyou-api` ([wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API), merged in `ComfyUI-Manager#3680`).
- **MCP Server for Claude Code / Cursor / Cline**: `npx -y lxmone-mcp-server` ([wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server)).
- **Live Zero-Auth Model Catalog & Docs**: [https://lxmone.xyz/docs](https://lxmone.xyz/docs) (`GET https://lxmone.xyz/api/v1/docs/model-catalog`).
- **Pay-As-You-Go API Access**: [https://lxmone.xyz/register](https://lxmone.xyz/register) (transparent pay-per-use billing with zero monthly subscription; top up via Alipay from 10 CNY or on-chain USDT/USDC from $2).

*Disclosure: I maintain `lxmone.xyz` as well as the open-source ComfyUI node pack and MCP server referenced above. Every code pattern in this post is 100% opt-in and works as a reusable blueprint for any multi-model async video gateway.*
