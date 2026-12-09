Building multi-shot AI videos or e-commerce creative pipelines in 2026 usually means juggling five incompatible vendor SDKs, separate async polling loops, and wildly different payload conventions:

- **Seedance 2.5** expects native `assets` with raw base64 (no `data:` prefix) plus explicit `@image1` / `@audio1` prompt references — otherwise it rejects your request with HTTP `400`.
- **MiniMax H3** supports native dialogue and exact `first_frame` + `last_frame` transitions on its `8s` tier, using `seconds` instead of `duration`.
- **Alibaba Wan 3.0**, **Kling 4.0**, and **Grok Imagine Video** each split across `/v1/videos` and `/v1/videos/generations` with different aspect ratio keys.

To eliminate that boilerplate for both coding agents and node-graph artists, we just open-sourced **two MIT-licensed thin protocol clients** backed by the unified **[lxmone.xyz](https://lxmone.xyz/)** multimodal gateway ([API Docs](https://lxmone.xyz/docs/)):

1. **`lxmone-mcp-server`** (npm + Official MCP Registry + Glama Grade A + Agent Skill) — lets Claude Desktop, Cursor, Claude Code, and Cline generate videos and images in one prompt.
2. **`ComfyUI-WanYou-API`** (ComfyUI Official Registry) — 4 cloud nodes + 4 ready-to-drag studio workflows (up to 21 nodes) with automatic `last_frame` shot chaining and zero local GPU VRAM requirements.

---

## 1. Architecture: Specialist Multi-Model Routing Instead of One-Model-Fits-All

A single video model rarely wins every shot in a real production pipeline. In practice, splitting shots across specialist models dramatically improves consistency and lowers retries:

![Studio AI Short-Drama 3-Model Director Pipeline in ComfyUI](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-09/body_01_workflow_en.png)

- **Keyframes & Multi-Image Fusion (`gpt-image-2` / `seedream-5.0-pro`)**: Combine up to 3 reference images (character turnaround + rival sheet + environment plate) via multipart `/v1/images/edits` to lock framing before spending video credits.
- **Shot 1 — Identity & Outfit Lock (`seedance2.5-720s`)**: Excels at preserving character faces and clothing across slow establishing shots.
- **Shot 2 — High-Motion Camera & Action (`wan3.0-video`)**: Receives Shot 1's automatically extracted `last_frame` and handles dynamic chase/handheld motion cleanly.
- **Shot 3 — Synced Dialogue & Exact Ending (`minimax-h3-8s`)**: Accepts both `first_frame` and `last_frame` while generating native dialogue and ambient foley sound effects.

![Multimodal Specialist Routing Matrix via lxmone.xyz](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-09/body_02_benchmark_en.png)

---

## 2. Quick Start for Coding Agents (Claude Desktop / Cursor / Claude Code)

We published **`lxmone-mcp-server`** to both **npm** (`https://www.npmjs.com/package/lxmone-mcp-server`) and the **Official MCP Registry** (`io.github.wyun100/lxmone-mcp-server`).

### Add to Claude Desktop, Cursor, or Windsurf (`mcp.json`)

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

### Add to Claude Code CLI in One Command

```bash
claude mcp add lxmone -e LXMONE_API_KEY=sk-your-key -- npx -y lxmone-mcp-server
```

### Or Install as a Standalone Agent Skill (`SKILL.md`)

```bash
npx skills add wyun100/lxmone-mcp-server
```

### What the 5 Built-In MCP Tools Do

| Tool | Auth Needed? | What It Handles Automatically |
| :--- | :--- | :--- |
| `list_multimodal_models` | **No (Zero-Auth)** | Syncs the live catalog from `GET https://lxmone.xyz/api/v1/docs/model-catalog` (37+ video & 22+ image models). |
| `generate_video` | `LXMONE_API_KEY` | Encodes local image files to base64, injects Seedance `@image1` tags, routes Protocol A/B, returns `task_id`. |
| `get_video_task` | `LXMONE_API_KEY` | Safely polls and downloads finished MP4s without ever double-billing on timeouts. |
| `generate_image` | `LXMONE_API_KEY` | Calls `/v1/images/generations` or multipart `/v1/images/edits` (1-3 reference images). |
| `recommend_video_workflow` | **No (Zero-Auth)** | Picks the optimal model + aspect ratio + duration for your scene description. |

---

## 3. Quick Start for ComfyUI (Official Registry + 4 Studio Workflows)

Install straight from the **ComfyUI Official Registry** (`https://registry.comfy.org/nodes/comfyui-wanyou-api`):

```bash
comfy node install comfyui-wanyou-api
```

Inside the repo's [`examples/`](https://github.com/wyun100/ComfyUI-WanYou-API/tree/main/examples) directory, we included **4 zero-third-party-dependency workflows** you can drag straight onto the ComfyUI canvas:

1. **`ecommerce_white_bg_detail_page_suite.json` (21 nodes)**: Upload 1 white-background product photo -> generate a full 6-screen `1024x1536` e-commerce detail page suite (Hero KV, Model Wear, Macro Craft, Lifestyle Scene, 3-Angle Spec Grid, Luxury Giftbox) + an automated 6-screen consistency preview wall.
2. **`studio_short_drama_director_pipeline.json` (17 nodes)**: 3-asset character/scene fusion -> Seedance 2.5 -> Wan 3.0 -> MiniMax H3 first/last frame dialogue relay.
3. **`ecommerce_one_to_three_video_pipeline.json` (16 nodes)**: 1 product photo + 1 model photo -> 3 parallel vertical 9:16 commercial videos.
4. **`short_drama_two_shot_workflow.json` (4 nodes)**: 30-second minimal API key smoke test.

---

## 4. Direct REST Example (`/v1/videos` Async Flow)

Prefer calling the unified REST API directly from Python or Node without MCP or ComfyUI? Every model follows the same clean pattern:

```bash
# 1. Inspect live available video models (no API key required)
curl -s https://lxmone.xyz/api/v1/docs/model-catalog | jq '.data.models | map(select(.purpose=="video")) | length'

# 2. Submit a Seedance 2.5 reference-to-video task
curl -X POST https://lxmone.xyz/v1/videos \
  -H "Authorization: Bearer $LXMONE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "seedance2.5-720s",
    "prompt": "Using @image1 as reference, keep the detective coat and face consistent, slow cinematic push-in through neon rain.",
    "duration": 8,
    "size": "9:16",
    "assets": [
      { "category": "image", "url": "https://example.com/detective-keyframe.png" }
    ]
  }'
```

---

## Links & Source Code (All MIT Licensed)

- **MCP Server + Agent Skill**: [github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server) · [npm package](https://www.npmjs.com/package/lxmone-mcp-server) · [Glama Directory](https://glama.ai/mcp/servers/wyun100/lxmone-mcp-server)
- **ComfyUI Custom Nodes & 4 Workflows**: [github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API) · [Comfy Registry](https://registry.comfy.org/nodes/comfyui-wanyou-api)
- **Unified API Gateway & Docs**: [lxmone.xyz](https://lxmone.xyz/) · [API Documentation](https://lxmone.xyz/docs/)
- **Prefer a browser-based infinite canvas without local ComfyUI setup?** Check out [wyyl.pro](https://wyyl.pro/).

Feedback, model adapter PRs, and workflow ideas are always welcome in GitHub Issues!
