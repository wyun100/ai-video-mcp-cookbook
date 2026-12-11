Wiring an LLM API into a Model Context Protocol (MCP) server takes twenty minutes. Wiring **asynchronous AI video generation** (`Seedance 2.5`, `Alibaba Wan 3.0`, `MiniMax H3`, `Kling 4.0`, `Grok Imagine Video`) into Claude Desktop, Cursor, Claude Code, or Cline breaks almost every assumption that works for text tools:

1. **The 60-second stdio timeout & double-billing trap**: A 720p/1080p video render reliably takes 45 to 180 seconds, while most MCP hosts abort hanging `stdio` tool calls after ~60 seconds. When a blocking `generate_video` tool times out, the coding agent sees a failure and calls `generate_video` again—billing the user twice while the first cloud render keeps running as an orphan.
2. **Context-window explosion on binary outputs**: Returning a 6 MB MP4 or 2 MB PNG as inline base64 inside an MCP `content` block immediately blows through the host model's token budget and crashes the conversation.
3. **Hardcoded Zod model enums rot within weeks**: Video gateways add new resolution/duration tiers (`seedance2.5-720s`, `minimax-h3-8s`, `minimax-h3-15s`, `wan3.0-video`, `gpt-image-2`) faster than anyone wants to bump npm package versions.

To solve all three cleanly across coding agents, we built and published **[`lxmone-mcp-server`](https://github.com/wyun100/lxmone-mcp-server)** (MIT-licensed, live on [npm](https://www.npmjs.com/package/lxmone-mcp-server), the Official MCP Registry as `io.github.wyun100/lxmone-mcp-server`, and [Glama Grade A](https://glama.ai/mcp/servers/wyun100/lxmone-mcp-server)) backed by the unified [`lxmone.xyz`](https://lxmone.xyz/) multimodal gateway.

This walkthrough covers the exact 5-tool MCP architecture in [`src/index.ts`](https://github.com/wyun100/lxmone-mcp-server/blob/main/src/index.ts), how to install it in Claude Desktop / Cursor / Claude Code (including the Node 22+ `NODE_USE_ENV_PROXY` pitfall), why we ship a 2-in-1 zero-dependency **Agent Skill (`SKILL.md`)** in the same repo, and a complete 85-line Node.js script that drives the MCP server programmatically via `@modelcontextprotocol/sdk`.

---

## 1. Architecture: Five Orthogonal MCP Tools Over `stdio`

Instead of cramming submission, polling, image fusion, and model selection into one fragile monolith, `lxmone-mcp-server` exposes five small Zod-validated tools over `StdioServerTransport`:

![Unified Multimodal Video & Image Architecture via MCP and lxmone.xyz](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-11/body_01_workflow_en.png)

| MCP Tool | Auth Required? | Latency | Core Engineering Responsibility |
| :--- | :--- | :--- | :--- |
| `list_multimodal_models` | **No (Zero-Auth)** | `<500ms` | Fetches live active capabilities (`resolutions`, `min_seconds`, `max_seconds`, `protocol_id`) from `GET https://lxmone.xyz/api/v1/docs/model-catalog` with 60s caching. |
| `recommend_video_workflow` | **No (Zero-Auth)** | `<5ms` | Deterministic specialist router: picks `seedance2.5-720s` for character consistency, `wan3.0-video` for text-to-video or high-motion action, `minimax-h3-8s`/`15s` for synced dialogue & first/last frame transitions, or `seedance2.5-480s` for fast low-cost previews. |
| `generate_image` | `LXMONE_API_KEY` | `8-25s` | Calls `/v1/images/generations` or multipart `/v1/images/edits` (1-3 local paths or HTTPS URLs) on `gpt-image-2` / `seedream-5.0-pro` and writes the PNG straight to `save_to_path` on disk. |
| `generate_video` | `LXMONE_API_KEY` | **`<2s` (`wait: false`)** | Reads local `reference_images` / `last_frame_image` from disk, normalizes 5 upstream video schemas, strips `data:` prefixes and injects `@image1` for Seedance 2.5, and returns `{ task_id, status }` immediately without blocking stdio. |
| `get_video_task` | `LXMONE_API_KEY` | `<1s` (poll) / `3-8s` (download) | Idempotently queries `GET /v1/videos/{task_id}` and streams the finished MP4 directly to `save_to_path` (preferring signed `metadata.direct_url` with authenticated `/v1/videos/{id}/content` fallback). |

### Three Design Decisions That Keep Agents Reliable

1. **`wait: false` is the default on `generate_video`**:
   In `src/index.ts`, the Zod schema explicitly sets `wait: z.boolean().default(false)`. The coding agent receives a compact JSON response containing `task_id` in under 2 seconds, continues editing project files or explaining next steps, and calls `get_video_task({ task_id, save_to_path: "./out/shot1.mp4" })` when ready—completely eliminating stdio timeout crashes and double-billing.
2. **Local disk paths in, local disk paths out**:
   The LLM never sees raw base64 megabytes. When a user says *"turn `./hero.png` into an 8-second 9:16 vertical clip using Seedance 2.5 and save it to `./out/shot1.mp4`"*, the MCP server reads `./hero.png` locally, encodes raw base64 internally, ensures `@image1` appears in the prompt (preventing `HTTP 400`), and streams the resulting MP4 bytes directly to `./out/shot1.mp4`—returning only a tiny ~300-byte JSON summary to the model context.
3. **Zero-auth discovery tools let anyone inspect the server before signing up**:
   Both `list_multimodal_models` and `recommend_video_workflow` execute with zero `LXMONE_API_KEY`, which also lets automated MCP directories like Glama Inspector validate tool schemas live in the browser.

---

## 2. Setup Guide: Claude Desktop, Cursor, Claude Code, Cline & Agent Skills

### Option A: Standard MCP Config (Claude Desktop, Cursor, Windsurf, Cline, Cherry Studio)

Drop this block into `claude_desktop_config.json`, `.cursor/mcp.json`, or Cline's MCP settings:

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

### Option B: One-Line Setup for Claude Code CLI

```bash
claude mcp add lxmone -e LXMONE_API_KEY=sk-your-key-from-lxmone-xyz -- npx -y lxmone-mcp-server
```

### The Node 22+ / Node 24+ Corporate & Local Proxy Gotcha

If your workstation routes outbound HTTPS through a local proxy (for example `http://127.0.0.1:7897` or a corporate Squid proxy), Node's built-in `undici` `fetch()` **ignores `HTTPS_PROXY` by default** unless `NODE_USE_ENV_PROXY=1` is explicitly enabled! Add both variables inside `"env"` in your `mcp.json`:

```json
"env": {
  "LXMONE_API_KEY": "sk-your-key-from-lxmone-xyz",
  "NODE_USE_ENV_PROXY": "1",
  "HTTPS_PROXY": "http://127.0.0.1:7897"
}
```

Without `NODE_USE_ENV_PROXY=1`, `npx -y lxmone-mcp-server` will launch fine over stdio and then stall with `fetch failed` on the first outbound HTTPS request.

### Option C: 2-in-1 Zero-Dependency Agent Skill (`SKILL.md` + CLI)

Not every agent runtime speaks MCP `stdio` (or sometimes you want shell-scriptable calls inside Codex, OpenCode, or CI containers). The exact same GitHub repo bundles [`skills/lxmone-multimodal/SKILL.md`](https://github.com/wyun100/lxmone-mcp-server/blob/main/skills/lxmone-multimodal/SKILL.md) plus a zero-dependency Node 18+ CLI helper (`scripts/lxmone_cli.mjs`):

```bash
# Install as an Agent Skill
npx skills add wyun100/lxmone-mcp-server

# Or run the zero-dependency CLI directly
node scripts/lxmone_cli.mjs models --purpose video
node scripts/lxmone_cli.mjs image --model gpt-image-2 --prompt "Cyberpunk detective 3-view sheet" --size 1536x1024 --out ./hero.png
node scripts/lxmone_cli.mjs video --model seedance2.5-720s --prompt "Slow 35mm push-in in neon rain" --aspect 9:16 --duration 8 --ref ./hero.png --wait --out ./shot1.mp4
```

![MCP stdio Server vs Zero-Dependency Agent Skill Comparison via lxmone.xyz](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-11/body_02_benchmark_en.png)

---

## 3. Programmatic Automation: Driving `lxmone-mcp-server` from Node.js (`mcp_storyboard_runner.mjs`)

One underrated superpower of shipping a clean `stdio` MCP server is that **any Node.js script can act as an MCP client** using `@modelcontextprotocol/sdk`—giving your CI jobs, Slack bots, or local build scripts the exact same schema translation, base64 encoding, and resumable polling that Claude Code uses.

Install the SDK (`npm install @modelcontextprotocol/sdk`), export `LXMONE_API_KEY`, and run this self-contained 85-line script. It spawns `npx -y lxmone-mcp-server` over stdio, queries the live catalog, generates a `gpt-image-2` anchor frame to `./out/hero_keyframe.png`, submits a non-blocking `seedance2.5-720s` video task, and polls `get_video_task` until `./out/shot1_seedance.mp4` lands cleanly on disk:

```javascript
#!/usr/bin/env node
// mcp_storyboard_runner.mjs — Programmatic MCP client for automated keyframe -> video pipelines
import fs from "node:fs/promises";
import path from "node:path";
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const API_KEY = process.env.LXMONE_API_KEY;
if (!API_KEY) {
  throw new Error("Set LXMONE_API_KEY before running (get one at https://lxmone.xyz/)");
}

function parseToolJson(result) {
  const textPart = (result.content || []).find((c) => c.type === "text");
  if (!textPart) throw new Error(`Unexpected MCP tool output: ${JSON.stringify(result)}`);
  return JSON.parse(textPart.text);
}

async function main() {
  const outDir = path.resolve("./out");
  await fs.mkdir(outDir, { recursive: true });
  const keyframePath = path.join(outDir, "hero_keyframe.png");
  const videoPath = path.join(outDir, "shot1_seedance.mp4");

  const transport = new StdioClientTransport({
    command: "npx",
    args: ["-y", "lxmone-mcp-server"],
    env: {
      ...process.env,
      LXMONE_API_KEY: API_KEY,
      NODE_USE_ENV_PROXY: process.env.HTTPS_PROXY ? "1" : "0",
    },
  });

  const client = new Client({ name: "storyboard-runner", version: "1.0.0" });
  await client.connect(transport);

  try {
    // 1. Live zero-auth catalog discovery (never hardcode stale model IDs)
    const catalog = parseToolJson(
      await client.callTool({
        name: "list_multimodal_models",
        arguments: { purpose: "video", family: "seedance" },
      })
    );
    console.log(`[catalog] Found ${catalog.count} live Seedance models:`, catalog.models.map((m) => m.name));

    // 2. Generate a clean 9:16 anchor keyframe directly to local disk
    const imgRes = parseToolJson(
      await client.callTool({
        name: "generate_image",
        arguments: {
          model: "gpt-image-2",
          prompt:
            "9:16 vertical cinematic neo-noir portrait of a detective in a dark navy trench coat standing under neon rain reflections, 35mm anamorphic lens, crisp face detail.",
          size: "1024x1536",
          save_to_path: keyframePath,
        },
      })
    );
    console.log("[image] Saved anchor keyframe ->", imgRes.saved_path || keyframePath);

    // 3. Non-blocking submit (returns task_id in <2s, auto-injects @image1 + raw base64)
    const submitted = parseToolJson(
      await client.callTool({
        name: "generate_video",
        arguments: {
          model: "seedance2.5-720s",
          prompt:
            "Keep the detective coat and face strictly consistent, slow cinematic 35mm push-in as neon rain streaks down the alley.",
          duration: 8,
          aspect_ratio: "9:16",
          resolution: "720p",
          reference_images: [keyframePath],
          wait: false,
        },
      })
    );
    const taskId = submitted.task_id;
    console.log(`[video] Submitted non-blocking task_id=${taskId}`);

    // 4. Safe idempotent polling loop (streams finished MP4 straight to disk)
    for (let attempt = 1; attempt <= 60; attempt++) {
      await new Promise((r) => setTimeout(r, 10_000));
      const polled = parseToolJson(
        await client.callTool({
          name: "get_video_task",
          arguments: { task_id: taskId, save_to_path: videoPath },
        })
      );
      const status = String(polled.status || "").toLowerCase();
      console.log(`[poll #${attempt}] status=${status} progress=${polled.progress ?? "-"}`);
      if (status === "completed" || status === "succeeded") {
        console.log("[done] Downloaded MP4 ->", polled.saved_path || videoPath);
        return;
      }
      if (status === "failed" || status === "unverified") {
        throw new Error(`Stopped cleanly with status=${status} (do not blindly resubmit task_id=${taskId})`);
      }
    }
    throw new Error(`Timed out waiting for task_id=${taskId}; inspect later with get_video_task.`);
  } finally {
    await client.close();
  }
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

---

## 4. Pairing MCP With ComfyUI & Visual Storyboard Workflows

Many teams use `lxmone-mcp-server` inside Claude Code / Cursor for scriptable creative iteration, and then hand winning prompts over to visual artists:

- **For ComfyUI artists (zero local GPU VRAM)**: Install our companion node pack from the **ComfyUI Official Registry** via `comfy node install comfyui-wanyou-api` ([github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API)), which ships 4 drag-and-drop studio JSON workflows (including the 21-node e-commerce detail suite and 17-node 3-model short-drama director pipeline).
- **For non-technical directors who want a browser infinite canvas**: Try [wyyl.pro](https://wyyl.pro/) to arrange keyframes and multi-model video branches visually without installing Node or Python.

---

## Source Code & Directories (MIT Licensed)

- **MCP Server + Agent Skill**: [github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server) · [npm package](https://www.npmjs.com/package/lxmone-mcp-server) · Official MCP Registry ID: `io.github.wyun100/lxmone-mcp-server` · [Glama Directory](https://glama.ai/mcp/servers/wyun100/lxmone-mcp-server)
- **ComfyUI Custom Nodes & Workflows**: [github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API) · [ComfyUI Official Registry](https://registry.comfy.org/nodes/comfyui-wanyou-api)
- **Unified Multimodal Gateway & Live Catalog**: [lxmone.xyz](https://lxmone.xyz/) · [API Documentation](https://lxmone.xyz/docs/) · Zero-auth catalog endpoint: `https://lxmone.xyz/api/v1/docs/model-catalog`

Open a GitHub Issue or PR if you want another video model protocol or MCP client example added!
