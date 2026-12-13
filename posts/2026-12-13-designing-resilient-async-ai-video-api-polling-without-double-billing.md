If you treat an AI video generation endpoint like a standard LLM chat completion endpoint, your client will eventually double-bill your account.

With text models (`POST /v1/chat/completions`), a 15-second read timeout followed by an automatic HTTP retry is mostly harmless. With cloud video models (`Seedance 2.5`, `Alibaba Wan 3.0`, `MiniMax H3`, `Kling 4.0`, `Grok Imagine Video 1.5`), a single 8-second 720p render reserves GPU compute the instant the `POST` body is accepted and stays in flight for 45 to 240 seconds. Wrap that `POST` in `axios-retry`, `urllib3.Retry`, Python `tenacity`, or an MCP host with a 60-second stdio timeout, and one transient network hiccup quietly spawns two or three identical renders in parallel—charging your balance every single time.

While building and maintaining two open-source clients against the same unified multimodal gateway—[`lxmone-mcp-server`](https://github.com/wyun100/lxmone-mcp-server) in TypeScript and [`ComfyUI-WanYou-API`](https://github.com/wyun100/ComfyUI-WanYou-API) (`v0.1.4`) in Python—we ran into every failure mode of long-running video APIs: silent `POST` retries, incompatible Protocol A/B schemas, transient `409` worker locks, `429 Retry-After` storms, `unverified` reconciliation states, and expired signed CDN URLs.

This post documents the exact state machine and crash-safe journaling pattern we use in production so your video jobs stay resumable across crashes with zero duplicate spend.

---

## 1. The Cardinal Rule: At-Most-Once `POST`, Infinitely Retriable `GET`

Every resilient video client splits generation into two strictly isolated phases separated by durable local state:

1. **Phase A — At-Most-Once Submission (`retries = 0`)**: Validate parameters against the live model catalog before making any network call, fire exactly one `POST` request, extract `task_id`, and immediately flush `{ job_key, task_id, model, created_at }` to a local append-only journal (`.video_tasks.jsonl`) or database row.
2. **Phase B — Idempotent Polling (`GET /v1/videos/{task_id}`)**: Read `task_id` from the journal and poll until terminal state. `GET` requests never allocate GPU compute and never bill credits—meaning your process can crash, reboot, hit a CI timeout, or lose Wi-Fi ten times and simply resume from `task_id`.

![Crash-Safe Async Video State Machine & Protocol A/B Router (lxmone.xyz/v1)](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-13/body_01_workflow_v2_en.png)

In `lxmone-mcp-server` (`src/client.ts`), this is why `generate_video` defaults to `wait: false` and returns `task_id` in under two seconds, while `get_video_task` handles polling separately. Inside ComfyUI, `ComfyUI-WanYou-API` exposes a dedicated `WanYouVideoQuery` node so artists can paste an existing `task_id` after a restart and pull the completed MP4 without ever re-running `WanYouVideoGenerate`.

---

## 2. Protocol A vs. Protocol B & The Polling HTTP State Machine

Even behind a unified base URL (`https://lxmone.xyz/v1`, documented at [lxmone.xyz/docs/](https://lxmone.xyz/docs/)), upstream video families still diverge across two submission endpoints and four distinct polling edge cases. Hardcoding a single `if (resp.status !== 200) throw` breaks real batch runs within hours:

| Scenario / Model Family | Wire Endpoint & Payload Shape | Exact Client Action | Why Naive Clients Break |
| :--- | :--- | :--- | :--- |
| **Protocol A: Seedance 2.5** (`seedance2.5-720s` / `480s`) | `POST /v1/videos` with `assets: [{ category: "image", data_base64: "<RAW_B64>" }]`, `size: "9:16"`, `duration` | Strip `data:image/jpeg;base64,` prefix and verify `@image1` appears in `prompt` before sending. | Passing a data-URI prefix or omitting `@image1` returns `400 Bad Request` immediately. |
| **Protocol A: Wan 3.0 & MiniMax H3** (`wan3.0-video`, `minimax-h3-8s`) | `POST /v1/videos` with `image_url` data URI (and `last_frame_image` + `seconds` on MiniMax H3) | Encode local image as `data:image/jpeg;base64,...` or pass public HTTPS URL. | Sending `duration` where a model expects `seconds` silently defaults clip length. |
| **Protocol A: URL-Only Models** (`kling-4.0`, `seedance2.5d`) | `POST /v1/videos` with `referenceImages: ["https://..."]`, `ratio`, `resolution` | Fail fast client-side if user passes local bytes without public HTTPS URLs. | Submitting raw base64 wastes upload bandwidth before failing upstream schema checks. |
| **Protocol B: Grok Video** (`grok-imagine-video-1.5-fast` / `lite`) | `POST /v1/videos/generations` with pixel `size` (`720x1280`), `seconds`, `reference_images: [{ url, role }]` | Map `9:16 -> 720x1280`, `16:9 -> 1280x720`, and set `role: "first_frame"` on `-lite`. | Posting to `/v1/videos` or sending aspect ratio `"9:16"` as `size` fails validation. |
| **Poll HTTP `429` / `409`** | `GET /v1/videos/{task_id}` | On `429`, sleep `max(5, Retry-After)` seconds. On `409`, treat as transient worker lock and sleep normal poll interval. | Throwing on `409` or `429` abandons a healthy render that finishes 30 seconds later. |
| **Status `unverified`** | `GET /v1/videos/{task_id}` JSON body | Stop polling and surface `task_id` for inspection—**never** auto-resubmit! | Billing reconciliation may still be settling; re-submitting causes 2x charges. |

![Naive HTTP Retry Wrappers vs Crash-Safe Journaled Async Video Polling](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-13/body_02_benchmark_v2_en.png)

---

## 3. Media Delivery Fallback & Credential-Leak Prevention

Once `GET /v1/videos/{task_id}` returns `status: "completed"` (or `"succeeded"`), downloading the MP4 has two subtle traps we fixed across both repositories:

1. **Two-Tier Download Fallback (`direct_url` -> `/v1/videos/{id}/content`)**: Extract `metadata.direct_url`, `video_url`, or `url` from the task JSON first. If that third-party signed CDN URL returns `403` (expired signature), `404`, or an empty body (`<= 1024` bytes), immediately fall back to the gateway's authenticated binary proxy `GET https://lxmone.xyz/v1/videos/{task_id}/content` with `Authorization: Bearer <key>`.
2. **Never Forward `Authorization` Headers to External Media Hosts (and Guard Against SSRF)**: When downloading `metadata.direct_url`, send an unauthenticated request—never attach your `Bearer sk-...` header to an external storage host. In `ComfyUI-WanYou-API v0.1.4`, we also added `validate_public_https_url()` (strict port-443 HTTPS + `ipaddress.is_global` DNS resolution check + `allow_redirects=False`) so a malformed or redirected media URL can never probe loopback or private LAN addresses.

---

## 4. Copy-Pasteable TypeScript Reference Client (Node 18+, Zero Dependencies)

Save the following script as `resumable_video_runner.mts` and run it directly with Node 22+ (`node resumable_video_runner.mts`) or `tsx`. It persists every `task_id` to `.video_tasks.jsonl` keyed by a deterministic `jobKey`, routes Protocol A and Protocol B payloads automatically, honors `429 Retry-After` and `409` locks, and streams completed MP4s through the two-tier CDN/content fallback:

```typescript
import { appendFile, mkdir, readFile, writeFile } from "node:fs/promises";
import path from "node:path";

const API_BASE = "https://lxmone.xyz/v1";
const API_KEY = (process.env.LXMONE_API_KEY || "").trim();
const JOURNAL_FILE = path.resolve("./.video_tasks.jsonl");

if (!API_KEY) {
  throw new Error("Set LXMONE_API_KEY first (create a pay-as-you-go key at https://lxmone.xyz/register)");
}

interface JournalEntry {
  jobKey: string;
  taskId: string;
  model: string;
  createdAt: string;
}

interface VideoJobSpec {
  jobKey: string;
  model: string;
  prompt: string;
  durationSec: number;
  aspectRatio: "16:9" | "9:16" | "1:1";
  referenceImagePath?: string;
  referenceImageUrl?: string;
  outputMp4Path: string;
}

const GROK_SIZE_MAP: Record<string, string> = {
  "16:9": "1280x720",
  "9:16": "720x1280",
  "1:1": "720x720",
};

async function loadJournal(): Promise<Map<string, JournalEntry>> {
  const map = new Map<string, JournalEntry>();
  try {
    const raw = await readFile(JOURNAL_FILE, "utf8");
    for (const line of raw.split("\n")) {
      if (!line.trim()) continue;
      const entry = JSON.parse(line) as JournalEntry;
      if (entry.jobKey && entry.taskId) map.set(entry.jobKey, entry);
    }
  } catch {
    // First run: journal does not exist yet
  }
  return map;
}

async function recordJournal(entry: JournalEntry): Promise<void> {
  await appendFile(JOURNAL_FILE, `${JSON.stringify(entry)}\n`, "utf8");
}

async function buildProtocolPayload(spec: VideoJobSpec): Promise<{ endpoint: string; payload: Record<string, unknown> }> {
  const lower = spec.model.toLowerCase();

  // Protocol B: Grok Imagine Video (/v1/videos/generations)
  if (lower.startsWith("grok-imagine-video")) {
    if (spec.referenceImagePath && !spec.referenceImageUrl) {
      throw new Error(`${spec.model} requires a public HTTPS referenceImageUrl (no inline base64).`);
    }
    const payload: Record<string, unknown> = {
      model: spec.model,
      prompt: spec.prompt,
      seconds: Math.max(4, Math.min(15, spec.durationSec)),
      size: GROK_SIZE_MAP[spec.aspectRatio] || "1280x720",
      aspect_ratio: spec.aspectRatio,
    };
    if (spec.referenceImageUrl) {
      payload.reference_images = [
        { url: spec.referenceImageUrl, role: lower.includes("lite") ? "first_frame" : "reference_image" },
      ];
    }
    return { endpoint: "/videos/generations", payload };
  }

  // Protocol A: Seedance 2.5 Native Assets (raw base64 + mandatory @image1 tag)
  if (lower.startsWith("seedance2.5-") && !lower.endsWith("d")) {
    const assets: Array<Record<string, string>> = [];
    if (spec.referenceImagePath) {
      const rawB64 = (await readFile(spec.referenceImagePath)).toString("base64");
      assets.push({ category: "image", data_base64: rawB64 });
    } else if (spec.referenceImageUrl) {
      assets.push({ category: "image", url: spec.referenceImageUrl });
    } else {
      throw new Error(`${spec.model} requires at least one reference image.`);
    }
    const prompt = /@image1\b/i.test(spec.prompt) ? spec.prompt : `Using @image1 as reference, ${spec.prompt}`;
    return {
      endpoint: "/videos",
      payload: { model: spec.model, prompt, duration: spec.durationSec, size: spec.aspectRatio, assets },
    };
  }

  // Protocol A: Wan 3.0 / MiniMax H3 (data URI or HTTPS image_url)
  const payload: Record<string, unknown> = {
    model: spec.model,
    prompt: spec.prompt,
    aspect_ratio: spec.aspectRatio,
  };
  if (lower.startsWith("minimax-h3")) {
    payload.seconds = spec.durationSec;
  } else {
    payload.duration = spec.durationSec;
  }
  if (spec.referenceImagePath) {
    const rawB64 = (await readFile(spec.referenceImagePath)).toString("base64");
    payload.image_url = `data:image/jpeg;base64,${rawB64}`;
  } else if (spec.referenceImageUrl) {
    payload.image_url = spec.referenceImageUrl;
  }
  return { endpoint: "/videos", payload };
}

async function submitAtMostOnce(spec: VideoJobSpec): Promise<string> {
  const journal = await loadJournal();
  const existing = journal.get(spec.jobKey);
  if (existing) {
    console.log(`[RESUME] Found existing task_id=${existing.taskId} for jobKey=${spec.jobKey}`);
    return existing.taskId;
  }

  const { endpoint, payload } = await buildProtocolPayload(spec);
  // Zero automatic retries on POST to guarantee zero duplicate billing
  const resp = await fetch(`${API_BASE}${endpoint}`, {
    method: "POST",
    headers: { Authorization: `Bearer ${API_KEY}`, "Content-Type": "application/json" },
    body: JSON.stringify(payload),
  });
  if (!resp.ok) {
    throw new Error(`POST ${endpoint} failed (HTTP ${resp.status}): ${(await resp.text()).slice(0, 400)}`);
  }
  const body = (await resp.json()) as Record<string, unknown>;
  const data = (body.data as Record<string, unknown> | undefined) || body;
  const taskId = String(body.id || body.task_id || data.id || data.task_id || "").trim();
  if (!taskId) throw new Error(`Missing task_id in submit response: ${JSON.stringify(body).slice(0, 300)}`);

  await recordJournal({ jobKey: spec.jobKey, taskId, model: spec.model, createdAt: new Date().toISOString() });
  console.log(`[SUBMITTED] jobKey=${spec.jobKey} -> task_id=${taskId} via ${endpoint}`);
  return taskId;
}

async function pollAndDownload(taskId: string, outPath: string, maxWaitSec = 600): Promise<string> {
  const deadline = Date.now() + maxWaitSec * 1000;

  while (Date.now() < deadline) {
    const poll = await fetch(`${API_BASE}/videos/${encodeURIComponent(taskId)}`, {
      headers: { Authorization: `Bearer ${API_KEY}` },
    });

    if (poll.status === 429) {
      const retryAfter = Number(poll.headers.get("Retry-After") || "15");
      await new Promise((r) => setTimeout(r, Math.max(5, retryAfter) * 1000));
      continue;
    }
    if (poll.status === 409) {
      // Transient worker lock; back off cleanly instead of failing
      await new Promise((r) => setTimeout(r, 10_000));
      continue;
    }
    if (!poll.ok) {
      throw new Error(`GET /videos/${taskId} failed (HTTP ${poll.status}): ${(await poll.text()).slice(0, 400)}`);
    }

    const raw = (await poll.json()) as Record<string, unknown>;
    const task = (raw.data as Record<string, unknown> | undefined) || raw;
    const status = String(task.status || "").toLowerCase();

    if (status === "completed" || status === "succeeded") {
      const meta = (task.metadata as Record<string, unknown> | undefined) || {};
      const directUrl = String(meta.direct_url || task.video_url || task.url || "").trim();
      let bytes: Buffer | null = null;

      // Tier 1: Direct CDN download WITHOUT forwarding Authorization header
      if (directUrl.startsWith("https://") && !directUrl.endsWith("/content")) {
        try {
          const cdn = await fetch(directUrl);
          if (cdn.ok) {
            const ab = await cdn.arrayBuffer();
            if (ab.byteLength > 1024) bytes = Buffer.from(ab);
          }
        } catch {
          // Fall through to Tier 2 authenticated proxy
        }
      }

      // Tier 2: Authenticated /v1/videos/{task_id}/content binary stream fallback
      if (!bytes) {
        const proxy = await fetch(`${API_BASE}/videos/${encodeURIComponent(taskId)}/content`, {
          headers: { Authorization: `Bearer ${API_KEY}` },
        });
        if (!proxy.ok) throw new Error(`Fallback /content failed (HTTP ${proxy.status})`);
        bytes = Buffer.from(await proxy.arrayBuffer());
      }

      const resolved = path.resolve(outPath);
      await mkdir(path.dirname(resolved), { recursive: true });
      await writeFile(resolved, bytes);
      console.log(`[SAVED] ${resolved} (${Math.round(bytes.byteLength / 1024)} KB)`);
      return resolved;
    }

    if (status === "unverified") {
      throw new Error(`Task ${taskId} returned 'unverified'. Inspect dashboard before manually re-submitting.`);
    }
    if (status === "failed" || status === "error") {
      throw new Error(`Task ${taskId} failed: ${JSON.stringify(task).slice(0, 400)}`);
    }

    await new Promise((r) => setTimeout(r, 10_000));
  }

  throw new Error(`Timed out waiting for ${taskId}; re-run the script to resume polling without re-submitting.`);
}

async function main(): Promise<void> {
  const job: VideoJobSpec = {
    jobKey: "ep01_shot01_rainy_alley_v1",
    model: "wan3.0-video",
    prompt: "Smooth handheld dolly push-in along a rain-slicked neon cobblestone alley at night, cinematic film grain.",
    durationSec: 8,
    aspectRatio: "9:16",
    outputMp4Path: "./renders/ep01_shot01.mp4",
  };
  const taskId = await submitAtMostOnce(job);
  await pollAndDownload(taskId, job.outputMp4Path);
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

---

## 5. Production Clients Already Implementing This Pattern (MIT Open Source)

You do not have to hand-roll this state machine from scratch if you are working inside Claude Code, Cursor, Cline, or ComfyUI:

- **MCP Server + Zero-Dependency Agent Skill (`npx -y lxmone-mcp-server`)**:
  - GitHub Source: [https://github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server)
  - Splits `generate_video` (`wait: false`) from `get_video_task` (`save_to_path`) so 60-second MCP stdio timeouts never trigger duplicate video renders.
- **ComfyUI Official Registry Nodes (`comfy node install comfyui-wanyou-api`, `v0.1.4` Active)**:
  - GitHub Source: [https://github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API)
  - Includes the dedicated `WanYouVideoQuery` resumable polling node plus [4 pure-English studio workflows in one ZIP (`v0.1.4`)](https://github.com/wyun100/ComfyUI-WanYou-API/releases/download/v0.1.4/ComfyUI-WanYou-4-Studio-Workflows.zip).
- **API Docs & Pay-as-You-Go Key**: Full endpoint schemas and live model status live at [https://lxmone.xyz/docs/](https://lxmone.xyz/docs/). Create a pay-as-you-go account at [https://lxmone.xyz/register](https://lxmone.xyz/register) (zero monthly subscription; Alipay starting from 10 CNY or on-chain USDT/USDC on BSC/Base/Arbitrum/Polygon starting from $2). If you prefer arranging multi-shot storyboards visually in a browser, you can also explore [wyyl.pro](https://wyyl.pro/).
