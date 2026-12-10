Generating a single decent AI product shot from a white-background SKU photo is easy. Generating a **six-screen vertical e-commerce detail page (`1024x1536` per screen)** where the bottle curvature, brand logo spelling, metallic cap bevel, and color temperature stay locked from Screen 01 (Hero KV) all the way to Screen 06 (Giftbox Unboxing) is where most local ComfyUI pipelines fall apart.

If you have tried building this with local Flux or SDXL + ControlNet + IP-Adapter + Inpaint masks, you already know the failure modes:

- **Logo & silhouette drift**: IP-Adapter preserves overall color palette but warps serif typography and small hardware clasps whenever you rotate into a lifestyle or model-held angle.
- **Cutout halo artifacts**: Mask-based background replacement leaves sharp white rim fringes around translucent glass, hair, and fine fabric edges.
- **VRAM saturation**: Batching six `1024x1536` ControlNet/IP-Adapter branches on a single workstation easily spikes past 16-24 GB VRAM and forces brittle sequential queueing.

To replace those 30-node local OOM graphs with something reproducible on an 8 GB laptop, we shipped **`ecommerce_white_bg_detail_page_suite.json`** inside [`ComfyUI-WanYou-API`](https://github.com/wyun100/ComfyUI-WanYou-API) (MIT, live on the ComfyUI Official Registry). It uses **21 nodes, 24 links, zero third-party custom node packs**, and routes all six `1024x1536` screens through unified multipart `/v1/images/edits` calls against **`gpt-image-2`** and **`seedream-5.0-pro`** via [`lxmone.xyz`](https://lxmone.xyz/).

This guide walks through the exact LiteGraph topology, why splitting screens across two specialist image models cuts logo-drift retries, the three `HTTP 400` traps inside `/v1/images/edits` multipart uploads, and a complete 85-line Python CLI script that runs the entire 6-screen factory in parallel and builds a 3x2 QA contact sheet automatically.

---

## 1. Graph Topology: Fanning Out 1 White-BG Anchor Tensor Across 21 Nodes

Instead of chaining Screen 01 -> Screen 02 -> Screen 03 sequentially (which accumulates generation loss at every hop), the workflow treats the original white-background SKU photo as an **immutable root tensor** (`[1, H, W, 3]`, `float32` normalized to `0.0..1.0`) that fans out in parallel to all six detail screens:

![21-Node White-BG to 6-Screen E-Commerce Detail Suite in ComfyUI](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-10/body_01_workflow_en.png)

The graph in [`examples/ecommerce_white_bg_detail_page_suite.json`](https://github.com/wyun100/ComfyUI-WanYou-API/blob/main/examples/ecommerce_white_bg_detail_page_suite.json) is partitioned into four clean LiteGraph zones (every node except `WanYouImageGenerate` is a built-in ComfyUI core node, validated in CI for link integrity and zero overlapping boxes):

1. **Zone 1 — Immutable Anchor Inputs (`LoadImage` x2)**:
   - Node 2 (`product_white_bg.png`, required): fans out via six outgoing links (`links 1, 2, 4, 5, 6, 7`) into `image_1` of all six `WanYouImageGenerate` nodes. Every single screen references the exact original SKU pixels, never a degraded derivative.
   - Node 3 (`model_reference.png`, optional): wires exclusively via `link 3` into `image_2` of **Screen 02 (Model Hand-Held / Wearing Fusion)**. When left disconnected, `WanYouImageGenerate` gracefully degrades to single-image editing; when connected, it triggers true 2-plate multipart fusion.
2. **Zone 2 — 6-Screen Specialist Generation Matrix (`WanYouImageGenerate` x6)**:
   - Every branch outputs exact `1024x1536` vertical assets (`2:3` mobile storefront aspect ratio) with dedicated lighting, framing, and copy-safe negative-space prompts.
3. **Zone 3 — Deterministic Ordered Archiving (`SaveImage` x6)**:
   - Writes predictable filenames (`01_hero_kv`, `02_model_wear`, `03_macro_craft`, `04_lifestyle`, `05_spec_grid`, `06_giftbox`) directly to `output/wanyou_detail_suite/` so downstream Shopify, Amazon A+, or TikTok Shop upload scripts never have to guess file order.
4. **Zone 4 — Automated 6-Screen QA Consistency Wall (`ImageBatch` x5 -> `PreviewImage`)**:
   - Five core `ImageBatch` nodes concatenate the six `[1, 1536, 1024, 3]` tensors into a single `[6, 1536, 1024, 3]` batch piped into one `PreviewImage` wall. Operators inspect product proportions, brand logo legibility, and color-temperature drift across the entire listing in a single glance before exporting.

---

## 2. Screen-by-Screen Specialist Routing & Production Prompt Matrix

Not every image editing model excels at every commercial shot. In side-by-side production tests across cosmetics, small electronics, and jewelry SKUs, routing layout-sensitive shots to **`gpt-image-2`** and micro-texture shots to **`seedream-5.0-pro`** produced significantly higher first-pass acceptance rates:

| Screen | Role | Specialist Model | Input Pins | Framing & Lighting Spec | Failure Mode Prevented |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01 · Hero KV** | Top-of-page conversion banner | `gpt-image-2` | `image_1` | Floating beige marble pedestal, soft key + rim light, clean upper negative space | Prevents cluttered top edges so designers can overlay headlines cleanly |
| **02 · Model Wear** | Human scale & trust proof | `gpt-image-2` | `image_1` + `image_2` | Natural window daylight, editorial 50mm portrait, authentic finger contact shadows | Eliminates pasted-on cutout halos and mismatched skin/product color cast |
| **03 · Macro Craft** | Material & finish close-up | `seedream-5.0-pro` | `image_1` | 85mm macro lens, 45-degree specular highlight on metal/glass/stitching | Preserves micro-brushed metal grain and crisp embossed logos at close range |
| **04 · Lifestyle Scene** | Real-world usage context | `gpt-image-2` | `image_1` | Sunlit oak desk, afternoon coffee & linen props, shallow depth of field | Keeps SKU geometry locked while harmonizing ambient bounce reflections |
| **05 · 3-Angle Spec Grid** | Technical dimensions & angles | `gpt-image-2` | `image_1` | Clean 3-panel orthographic layout (front, 45-degree side, rear) on light gray studio backdrop | Stops multi-panel compositions from merging or duplicating product parts |
| **06 · Luxury Giftbox** | Unboxing & gifting closer | `seedream-5.0-pro` | `image_1` | Matte textured gift box, satin ribbon accent, warm editorial tabletop glow | Delivers realistic paper fiber, ribbon folds, and soft box-interior shadows |

![6-Screen Specialist Routing & Multipart Edit Matrix via lxmone.xyz](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-10/body_02_benchmark_en.png)

### Copy-Pasteable Pure-English Prompt Templates (Screens 01-06)

Each prompt begins with an explicit **identity-lock directive** before describing camera geometry and lighting:

- **Screen 01 (Hero KV — `gpt-image-2`)**:
  > `Strictly preserve the exact shape, proportions, colors, surface finish, and printed logo of the product in image 1. Place the product centered on a minimalist matte beige travertine pedestal with subtle water-ripple caustics, soft studio key light and crisp rim lighting. Reserve clean uncluttered negative space across the upper 30% of the frame for typography. Vertical 2:3 commercial hero poster photography, ultra-sharp 8K.`
- **Screen 02 (Model Fusion — `gpt-image-2`, `image_1` + `image_2`)**:
  > `Strictly preserve the exact product geometry and logo from image 1 and the model face, hairstyle, and styling from image 2. Editorial commercial lifestyle portrait showing the model naturally holding and presenting the product in soft afternoon window light, realistic finger occlusion and subtle contact shadows on the surface, 50mm f/2.0 lens, zero cutout edges.`
- **Screen 03 (Macro Craft — `seedream-5.0-pro`)**:
  > `Strictly preserve the exact materials, hardware details, and logo typography of the product in image 1. Extreme 45-degree commercial macro close-up shot with an 85mm lens highlighting surface texture, precision edges, and controlled specular reflections against a muted dark slate studio background, razor-sharp focus falloff.`
- **Screen 04 (Lifestyle Scene — `gpt-image-2`)**:
  > `Strictly preserve the exact appearance and proportions of the product in image 1. Place the product naturally on a sunlit warm oak desk beside a ceramic espresso cup and linen notebook, soft morning window blinds shadow streaks, authentic ambient color bounce on the product body, commercial editorial photography.`
- **Screen 05 (3-Angle Spec Grid — `gpt-image-2`)**:
  > `Strictly preserve the exact design, proportions, and markings of the product in image 1. Clean commercial e-commerce specification sheet arranged as three balanced studio views on a seamless neutral light-gray backdrop: straight-on front view, 45-degree three-quarter view, and rear detail view. Even shadowless softbox lighting, no random text labels.`
- **Screen 06 (Luxury Giftbox — `seedream-5.0-pro`)**:
  > `Strictly preserve the exact product silhouette, color, and logo from image 1. Present the product nestled beside an open matte textured luxury gift box with a muted champagne satin ribbon and structured foam insert on a warm minimalist tabletop, soft editorial glow, high-end unboxing closer shot.`

---

## 3. Under the Hood: Multipart `/v1/images/edits` Serialization & 3 HTTP 400 Traps

Inside [`nodes.py`](https://github.com/wyun100/ComfyUI-WanYou-API/blob/main/nodes.py) (`WanYouImageGenerate.generate`) and [`wanyou_client.py`](https://github.com/wyun100/ComfyUI-WanYou-API/blob/main/wanyou_client.py) (`generate_or_edit_image`), ComfyUI's `IMAGE` tensors never touch the local disk before upload. They are clipped from `float32 [0.0, 1.0]` to `uint8`, serialized to lossless RGBA PNG bytes in an `io.BytesIO` buffer, and submitted to `POST https://lxmone.xyz/v1/images/edits`.

If you write your own backend integration against `/v1/images/edits`, watch out for these **three production traps**:

1. **Multipart field naming (`image[]` vs singular `image`)**:
   Multi-image editing on **`gpt-image-2`** and **`seedream-5.0-pro`** expects repeated multipart fields named **`image[]`** (`("image[]", ("source_1.png", png1, "image/png"))`, `("image[]", ("source_2.png", png2, "image/png"))`). However, **`gpt-image-2a`** expects singular **`image`** when uploading a single reference photo. In `wanyou_client.py`, we route this explicitly:
   ```python
   field_name = "image" if model_name.strip().lower() == "gpt-image-2a" and len(src) == 1 else "image[]"
   files = [
       (field_name, (f"source_{idx + 1}.png", pil_to_png_bytes(img), "image/png"))
       for idx, img in enumerate(src)
   ]
   ```
2. **Never manually set `Content-Type: multipart/form-data`**:
   In both Python `requests` and Node/Browser `FormData`, manually specifying `"Content-Type": "multipart/form-data"` omits the auto-generated `; boundary=----...` token and triggers an immediate `HTTP 400` malformed multipart error. Always pass only `{"Authorization": f"Bearer {api_key}"}` and let the HTTP client synthesize the boundary header.
3. **Dual response format handling (`b64_json` vs signed `url`)**:
   Depending on upstream model family, `data[0]` in the JSON response returns either inline `b64_json` or a short-lived signed CDN `url`. Always check `first.get("b64_json")` first, fall back to `requests.get(first["url"])` immediately while the signed token is fresh, and normalize back to RGB before converting to a `[1, H, W, 3]` tensor.

---

## 4. Complete Runnable Python Script: Parallel 6-Screen Detail Factory (`generate_detail_suite.py`)

Want to batch 50 SKUs in CI or a backend job without opening the ComfyUI GUI? Save this self-contained script (`pip install requests pillow`), export `LXMONE_API_KEY`, and pass your white-BG SKU PNG (plus an optional model reference PNG). It executes all six `1024x1536` screens concurrently (`max_workers=3` to stay polite on rate limits) and automatically stitches a **3x2 `qa_contact_sheet.jpg`** for instant visual review:

```python
#!/usr/bin/env python3
"""1 white-BG SKU photo -> 6 vertical 1024x1536 detail screens + 3x2 QA contact sheet."""

import argparse
import base64
import io
import os
from concurrent.futures import ThreadPoolExecutor, as_completed
from pathlib import Path
from typing import List, Optional, Tuple

import requests
from PIL import Image

BASE_URL = os.environ.get("LXMONE_BASE_URL", "https://lxmone.xyz/v1").rstrip("/")
API_KEY = os.environ["LXMONE_API_KEY"]

SCREENS = [
    ("01_hero_kv", "gpt-image-2", False,
     "Strictly preserve the exact shape, proportions, colors, and logo of the product in image 1. Place it centered on a minimalist matte beige travertine pedestal with soft studio key and rim light, subtle water-ripple caustics, and clean negative space in the upper 30% for headline typography. 2:3 commercial hero poster, 8K."),
    ("02_model_wear", "gpt-image-2", True,
     "Strictly preserve the exact product from image 1 and the model identity from image 2 (if provided). Editorial lifestyle portrait showing the product naturally held in soft daylight window light, authentic finger contact shadows, 50mm f/2.0 lens, zero cutout rim artifacts."),
    ("03_macro_craft", "seedream-5.0-pro", False,
     "Strictly preserve the exact materials, surface finish, and logo typography of the product in image 1. Extreme 45-degree 85mm macro close-up emphasizing micro-texture, bevel edges, and controlled specular reflections against muted dark slate."),
    ("04_lifestyle", "gpt-image-2", False,
     "Strictly preserve the exact appearance and proportions of the product in image 1. Place it naturally on a sunlit warm oak desk beside an espresso cup and linen notebook, soft morning window shadow streaks, realistic ambient color bounce."),
    ("05_spec_grid", "gpt-image-2", False,
     "Strictly preserve the exact design and markings of the product in image 1. Clean 3-angle orthographic studio specification sheet (front, 45-degree three-quarter, rear view) on a seamless neutral light-gray backdrop, even softbox lighting, no random text."),
    ("06_giftbox", "seedream-5.0-pro", False,
     "Strictly preserve the exact product silhouette, finish, and logo from image 1. Present the product beside an open matte luxury gift box with a muted champagne satin ribbon and structured insert on a warm editorial tabletop."),
]


def to_png_bytes(path: Path) -> bytes:
    buf = io.BytesIO()
    Image.open(path).convert("RGBA").save(buf, format="PNG")
    return buf.getvalue()


def render_screen(
    name: str, model: str, use_model_ref: bool, prompt: str,
    product_png: bytes, model_png: Optional[bytes], outdir: Path,
) -> Tuple[str, Path]:
    sources: List[Tuple[str, bytes]] = [("product.png", product_png)]
    if use_model_ref and model_png is not None:
        sources.append(("model_ref.png", model_png))

    field = "image" if model.lower() == "gpt-image-2a" and len(sources) == 1 else "image[]"
    files = [(field, (fname, data, "image/png")) for fname, data in sources]

    # Do NOT set Content-Type manually so requests generates the multipart boundary.
    resp = requests.post(
        f"{BASE_URL}/images/edits",
        headers={"Authorization": f"Bearer {API_KEY}"},
        data={"model": model, "prompt": prompt, "size": "1024x1536", "n": "1"},
        files=files,
        timeout=180,
    )
    resp.raise_for_status()
    first = (resp.json().get("data") or [{}])[0]
    if first.get("b64_json"):
        img = Image.open(io.BytesIO(base64.b64decode(first["b64_json"]))).convert("RGB")
    elif first.get("url"):
        dl = requests.get(first["url"], timeout=120)
        dl.raise_for_status()
        img = Image.open(io.BytesIO(dl.content)).convert("RGB")
    else:
        raise RuntimeError(f"Unexpected response for {name}: {resp.text[:300]}")

    out_path = outdir / f"{name}.png"
    img.save(out_path, format="PNG")
    print(f"[ok] {out_path.name} ({model}, {img.size[0]}x{img.size[1]})")
    return name, out_path


def build_contact_sheet(paths: List[Path], out_file: Path) -> None:
    thumb_w, thumb_h, pad = 512, 768, 24
    sheet = Image.new("RGB", (thumb_w * 3 + pad * 4, thumb_h * 2 + pad * 3), (15, 20, 32))
    for idx, p in enumerate(paths[:6]):
        im = Image.open(p).convert("RGB").resize((thumb_w, thumb_h), Image.Resampling.LANCZOS)
        col, row = idx % 3, idx // 3
        sheet.paste(im, (pad + col * (thumb_w + pad), pad + row * (thumb_h + pad)))
    sheet.save(out_file, format="JPEG", quality=92)
    print(f"[qa] Saved 6-screen consistency contact sheet -> {out_file}")


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--product", required=True, help="White-BG SKU PNG/JPG path")
    ap.add_argument("--model-ref", default="", help="Optional model reference photo for Screen 02")
    ap.add_argument("--outdir", default="./detail_suite_out")
    args = ap.parse_args()

    out = Path(args.outdir)
    out.mkdir(parents=True, exist_ok=True)
    prod_bytes = to_png_bytes(Path(args.product))
    mod_bytes = to_png_bytes(Path(args.model_ref)) if args.model_ref else None

    results = {}
    with ThreadPoolExecutor(max_workers=3) as pool:
        futs = [
            pool.submit(render_screen, name, model, use_ref, prompt, prod_bytes, mod_bytes, out)
            for name, model, use_ref, prompt in SCREENS
        ]
        for fut in as_completed(futs):
            k, p = fut.result()
            results[k] = p

    ordered = [results[s[0]] for s in SCREENS if s[0] in results]
    build_contact_sheet(ordered, out / "qa_contact_sheet.jpg")
```

---

## 5. One-Command Install in ComfyUI & Coding Agents (MCP)

### Option A: ComfyUI Visual Node Graph (Zero Local GPU VRAM)

Install directly from the **ComfyUI Official Registry**:

```bash
comfy node install comfyui-wanyou-api
```

Then drag [`examples/ecommerce_white_bg_detail_page_suite.json`](https://github.com/wyun100/ComfyUI-WanYou-API/blob/main/examples/ecommerce_white_bg_detail_page_suite.json) straight onto your ComfyUI canvas, set `LXMONE_API_KEY` (or paste your key once in the node), drop your white-BG SKU image into Node 2, and press **Queue Prompt**.

### Option B: Trigger the Same Multipart Edits from Claude Code / Cursor / Cline

If you prefer orchestrating e-commerce assets from your coding agent, our MIT MCP server exposes `generate_image` (supporting 1-3 local file paths for `/v1/images/edits` automatically):

```bash
claude mcp add lxmone -e LXMONE_API_KEY=sk-your-key -- npx -y lxmone-mcp-server
```

---

## Source Code & Live Documentation (MIT Licensed)

- **ComfyUI Custom Nodes & 21-Node Detail Suite JSON**: [github.com/wyun100/ComfyUI-WanYou-API](https://github.com/wyun100/ComfyUI-WanYou-API) · [ComfyUI Official Registry](https://registry.comfy.org/nodes/comfyui-wanyou-api)
- **MCP Server + Agent Skill (`npx -y lxmone-mcp-server`)**: [github.com/wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server) · [npm package](https://www.npmjs.com/package/lxmone-mcp-server) · [Glama Directory](https://glama.ai/mcp/servers/wyun100/lxmone-mcp-server)
- **Unified Multimodal Gateway & Live Catalog**: [lxmone.xyz](https://lxmone.xyz/) · [API Documentation](https://lxmone.xyz/docs/)
- **Want a zero-install browser infinite canvas for visual e-commerce & video teams?** Try [wyyl.pro](https://wyyl.pro/).

Let us know in GitHub Issues which vertical (beauty, apparel, consumer electronics, or furniture) you would like templated next!
