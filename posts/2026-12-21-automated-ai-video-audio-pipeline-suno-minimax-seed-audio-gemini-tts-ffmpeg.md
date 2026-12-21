Most tutorials on AI video generation stop the second an `.mp4` lands on disk. In production — whether you are shipping short dramas, product ads, or automated explainers — **a silent clip is only halfway done**.

Finishing the soundtrack programmatically means juggling **three incompatible audio wire protocols**:

1. **Synchronous long-running music endpoints** (`suno-v5.5` and `minimax-music-3` over `POST /v1/chat/completions`) that hold the HTTP connection open for 3–6 minutes and will **double-bill** if your HTTP client retries on a 60-second timeout.
2. **Asynchronous speech and multimodal dubbing queues** (`seed-audio-1.5` and `seed-tts-3.0` over `POST /v1/audio/generations` + `GET /v1/audio/tasks/{id}`) with strict mutual-exclusion rules between image references and audio/video references.
3. **Headerless raw PCM synthesis** (`gemini-3.8-flash-tts` over `POST /v1beta/models/gemini-3.8-flash-tts:generateContent`), which returns base64-encoded `audio/l16; rate=24000; channels=1` bytes that turn into harsh white noise if saved directly as `.wav` without a 44-byte RIFF header.

In this guide, we build a complete, battle-tested **Python 3.12 + FFmpeg audio post-production pipeline** that unifies all five live audio models behind a single API key, eliminates double-billing and PCM corruption traps, and masters narration + BGM onto your AI video with **FFmpeg sidechain ducking and `-14 LUFS` loudness normalization**.

![3 Specialized AI Audio Engines and 4-Step FFmpeg Mastering Pipeline](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-21/body_01_workflow_en.png)

---

## 1. Live Protocol Matrix Across 5 Active Audio Models

All five audio endpoints below are verified live against the zero-auth catalog at `GET https://lxmone.xyz/api/v1/docs/model-catalog` (`purpose == "audio"`, `available == true`):

| Live Model ID | Wire Protocol (`protocol_id`) | Endpoint & Flow | Input Limits & Reference Media | Output Format & Client Pitfall |
|---|---|---|---|---|
| **`suno-v5.5`** | `openai-chat-music` | Sync `POST /v1/chat/completions` (`stream: false`) | Prompt + optional `tags`, `title`, `make_instrumental` (`<= 3000` UTF-16 code units) | Time-limited audio URL in `choices[0].message.content`; set **`timeout=600s` and `retries=0`** |
| **`minimax-music-3`** | `openai-chat-music` | Sync `POST /v1/chat/completions` (`stream: false`) | 1–32 text messages (`<= 3000` UTF-16 code units), optional boolean `instrumental` | Time-limited audio URL (avg ~5m21s); set **`timeout=600s` and `retries=0`** |
| **`seed-audio-1.5`** | `async-audio-generations` | Async `POST /v1/audio/generations` -> `GET /v1/audio/tasks/{id}` | Text-reading (`<= 300` chars, numeric `voice_id`) OR omni-dubbing (`<= 10000` chars, 1 image **OR** up to 6 audio + 1 video) | MP3/audio URL (`metadata.direct_url` / `audio_url` / `url`); **`reference_images` is mutually exclusive with audio/video refs** |
| **`seed-tts-3.0`** | `async-audio-generations` | Async `POST /v1/audio/generations` -> `GET /v1/audio/tasks/{id}` | Pure text (`1–10000` chars), 50 built-in numeric voice IDs, optional `callback_url` | MP3 download URL; persist `task_id` receipt before polling |
| **`gemini-3.8-flash-tts`** | `gemini-native-tts` | Sync `POST /v1beta/models/gemini-3.8-flash-tts:generateContent` | Text (`<= 8192` tokens), 30 prebuilt voices (`Kore`, `Puck`, `Aoede`, etc.), multi-speaker, 130+ languages | Base64 **headerless raw PCM** (`audio/l16; rate=24000; channels=1`) — **must wrap in RIFF/WAV header** |

Notice how cleanly the three roles complement each other:
- Use **`suno-v5.5`** or **`minimax-music-3`** for custom full-length instrumental beds or vocal theme hooks.
- Use **`gemini-3.8-flash-tts`** for fast, multi-language or multi-speaker voiceover across 130+ languages.
- Use **`seed-tts-3.0`** for long-form 10,000-character narration in MP3, or **`seed-audio-1.5`** when dubbing directly against a reference video clip or voice sample.

---

## 2. Trap #1: Synchronous 600-Second Music Generation Without Double-Billing

Both `suno-v5.5` and `minimax-music-3` expose an OpenAI-compatible `POST /v1/chat/completions` interface — which tricks many developers into reusing their standard LLM client.

That almost always breaks in production for two reasons:
1. **Default timeouts abort healthy renders**: `minimax-music-3` averages roughly 5 minutes 21 seconds per full song. A standard 60-second `httpx` or OpenAI SDK read timeout kills the socket mid-generation.
2. **Automatic retries cause silent double-billing**: Retry middleware (`tenacity`, `urllib3.Retry`, or SDK `max_retries=2`) sees the read timeout and fires a second `POST /v1/chat/completions`, paying twice while still timing out again.
3. **Returned audio URLs are time-limited**: Never store only the raw markdown link in a database and expect it to stay alive tomorrow — extract the URL immediately and download the binary to local disk or your own object store.

Here is a hardened Python 3.12 client that enforces `timeout=(15.0, 600.0)`, explicitly sets **zero automatic transport retries**, handles both `minimax-music-3` (`instrumental`) and `suno-v5.5` (`make_instrumental`, `tags`, `title`), and downloads the track immediately:

```python
from __future__ import annotations

import os
import re
from pathlib import Path
from typing import Any, Literal

import httpx

BASE_URL = "https://lxmone.xyz/v1"
API_KEY = os.environ["LXMONE_API_KEY"]  # https://lxmone.xyz/register

AUDIO_URL_RE = re.compile(
    r"https?://[^\s)\"'<>]+\.(?:mp3|wav|m4a|flac|ogg)(?:\?[^\s)\"'<>]+)?",
    re.IGNORECASE,
)
ANY_URL_RE = re.compile(r"https?://[^\s)\"'<>]+", re.IGNORECASE)


def generate_music_track(
    *,
    model: Literal["suno-v5.5", "minimax-music-3"],
    prompt: str,
    output_path: str | Path,
    instrumental: bool = True,
    tags: str | None = None,
    title: str | None = None,
) -> Path:
    """Generate a full BGM track over sync /v1/chat/completions with 600s timeout and 0 retries."""
    if len(prompt.encode("utf-16-le")) // 2 > 3000:
        raise ValueError("Music prompt exceeds 3000 UTF-16 code units")

    payload: dict[str, Any] = {
        "model": model,
        "messages": [{"role": "user", "content": prompt.strip()}],
        "stream": False,
    }
    if model == "minimax-music-3":
        payload["instrumental"] = instrumental
    else:
        payload["make_instrumental"] = instrumental
        if tags:
            payload["tags"] = tags.strip()
        if title:
            payload["title"] = title.strip()

    # Critical: 600s read timeout and retries=0 to prevent double-billing on slow renders
    transport = httpx.HTTPTransport(retries=0)
    timeout = httpx.Timeout(connect=15.0, read=600.0, write=30.0, pool=15.0)
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
    }

    with httpx.Client(transport=transport, timeout=timeout) as client:
        resp = client.post(f"{BASE_URL}/chat/completions", headers=headers, json=payload)
        resp.raise_for_status()
        body = resp.json()
        content = str(body["choices"][0]["message"]["content"] or "")

        match = AUDIO_URL_RE.search(content) or ANY_URL_RE.search(content)
        if not match:
            raise RuntimeError(f"No downloadable audio URL found in response: {content[:300]}")
        audio_url = match.group(0).rstrip(".,;]")

        # Download immediately before the signed URL expires; never forward our API Bearer key to CDN
        dl = client.get(audio_url, follow_redirects=True, timeout=120.0)
        dl.raise_for_status()

        dest = Path(output_path)
        dest.parent.mkdir(parents=True, exist_ok=True)
        tmp = dest.with_suffix(dest.suffix + ".part")
        tmp.write_bytes(dl.content)
        tmp.replace(dest)
        return dest
```

![3 Incompatible AI Audio Protocols and Production Failure Modes Solved](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-21/body_02_benchmark_en.png)

---

## 3. Trap #2: Wrapping Gemini 3.8 Flash TTS Headerless Raw PCM (`audio/l16`) into Standard WAV

`gemini-3.8-flash-tts` is ideal for crisp, fast narration across 130+ languages and 30 prebuilt voices (`Kore`, `Puck`, `Aoede`, `Charon`, `Fenrir`, etc.) — and it runs on the native Gemini `:generateContent` route (`POST https://lxmone.xyz/v1beta/models/gemini-3.8-flash-tts:generateContent`).

The gotcha is the payload inside `candidates[0].content.parts[*].inlineData`:
- `mimeType` is `audio/l16; rate=24000; channels=1` (headerless 16-bit signed little-endian linear PCM).
- If you decode the base64 bytes and write them straight to `voice.wav`, players and FFmpeg fail with `Invalid data found when processing input` (or interpret raw bytes as static) because the 44-byte RIFF/WAVE header is missing.

You do not need `pydub`, `scipy`, or `soundfile` to fix this. Python's standard library `wave` module writes a spec-compliant WAV header in 5 lines — and dynamically parsing `rate=(\d+)` from `mimeType` keeps your script immune to future sample-rate changes:

```python
import base64
import re
import wave
from pathlib import Path

import httpx

ORIGIN = "https://lxmone.xyz"
RATE_RE = re.compile(r"rate=(\d+)", re.IGNORECASE)


def synthesize_gemini_tts_wav(
    *,
    text: str,
    output_wav: str | Path,
    voice_name: str = "Kore",
) -> Path:
    """Call gemini-3.8-flash-tts and wrap raw audio/l16 PCM bytes into a valid WAV file."""
    url = f"{ORIGIN}/v1beta/models/gemini-3.8-flash-tts:generateContent"
    payload = {
        "contents": [{"parts": [{"text": text.strip()}]}],
        "generationConfig": {
            "responseModalities": ["AUDIO"],
            "speechConfig": {
                "voiceConfig": {
                    "prebuiltVoiceConfig": {"voiceName": voice_name}
                }
            },
        },
    }
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
    }

    with httpx.Client(timeout=120.0) as client:
        resp = client.post(url, headers=headers, json=payload)
        resp.raise_for_status()
        body = resp.json()

    parts = body.get("candidates", [{}])[0].get("content", {}).get("parts", [])
    inline = next((p.get("inlineData") for p in parts if isinstance(p, dict) and p.get("inlineData", {}).get("data")), None)
    if not inline:
        raise RuntimeError(f"Missing inlineData audio in Gemini TTS response: {str(body)[:400]}")

    pcm_bytes = base64.b64decode(inline["data"])
    mime_type = str(inline.get("mimeType") or "audio/l16;rate=24000")
    rate_match = RATE_RE.search(mime_type)
    sample_rate = int(rate_match.group(1)) if rate_match else 24000

    dest = Path(output_wav)
    dest.parent.mkdir(parents=True, exist_ok=True)
    tmp = dest.with_suffix(".wav.part")
    with wave.open(str(tmp), "wb") as wf:
        wf.setnchannels(1)          # mono
        wf.setsampwidth(2)          # 16-bit signed L16 PCM (2 bytes/sample)
        wf.setframerate(sample_rate)
        wf.writeframes(pcm_bytes)
    tmp.replace(dest)
    return dest
```

---

## 4. Trap #3: Async Omni-Dubbing (`seed-audio-1.5`) & Mutual-Exclusion Guardrails

When you need **voice cloning from reference clips**, **direct video-conditioned dubbing** (`seed-audio-1.5`), or **long-form 10,000-character MP3 narration** (`seed-tts-3.0`), the async queue lives at:
- Submit: `POST https://lxmone.xyz/v1/audio/generations`
- Poll: `GET https://lxmone.xyz/v1/audio/tasks/{task_id}`

Two production rules prevent avoidable 400 errors and duplicate spend:
1. **Mutual-exclusion pre-flight check (`seed-audio-1.5`)**: You may pass up to 1 reference image (`reference_images`) **OR** up to 6 reference audio clips (`reference_audios`) + 1 reference video (`reference_videos`), **never both in the same request**. Validating this locally before making the network call saves an immediate rejection.
2. **Persist a `.audio_receipt.json` file on submit**: Just like async video jobs, save `task_id` to disk immediately after `POST /v1/audio/generations` returns so a dropped network connection resumes `GET /v1/audio/tasks/{task_id}` instead of resubmitting a second billable job.

```python
import hashlib
import json
import time
from pathlib import Path
from typing import Any, Literal

import httpx


def run_async_seed_audio(
    *,
    model: Literal["seed-audio-1.5", "seed-tts-3.0"],
    text: str,
    output_path: str | Path,
    voice_id: str | None = None,
    reference_images: list[str] | None = None,
    reference_audios: list[str] | None = None,
    reference_videos: list[str] | None = None,
) -> Path:
    """Submit and receipt-poll seed-audio-1.5 or seed-tts-3.0 via /v1/audio/generations."""
    ref_imgs = [u.strip() for u in (reference_images or []) if u.strip()]
    ref_auds = [u.strip() for u in (reference_audios or []) if u.strip()]
    ref_vids = [u.strip() for u in (reference_videos or []) if u.strip()]

    if model == "seed-audio-1.5":
        if ref_imgs and (ref_auds or ref_vids):
            raise ValueError("seed-audio-1.5: reference_images is mutually exclusive with reference_audios/reference_videos")
        if len(ref_imgs) > 1 or len(ref_auds) > 6 or len(ref_vids) > 1:
            raise ValueError("seed-audio-1.5 limits exceeded (max 1 image OR 6 audio + 1 video)")

    payload: dict[str, Any] = {"model": model, "prompt": text.strip()}
    if voice_id:
        payload["voice_id"] = voice_id.strip()
    if model == "seed-audio-1.5":
        if ref_imgs:
            payload["reference_images"] = ref_imgs
        if ref_auds:
            payload["reference_audios"] = ref_auds
        if ref_vids:
            payload["reference_videos"] = ref_vids

    fingerprint = hashlib.sha256(json.dumps(payload, sort_keys=True).encode("utf-8")).hexdigest()
    dest = Path(output_path)
    receipt = Path(f"{dest}.audio_receipt.json")
    headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

    with httpx.Client(transport=httpx.HTTPTransport(retries=0), timeout=90.0) as client:
        task_id: str | None = None
        if receipt.is_file():
            saved = json.loads(receipt.read_text(encoding="utf-8"))
            if saved.get("fingerprint") == fingerprint and saved.get("task_id"):
                task_id = saved["task_id"]

        if not task_id:
            resp = client.post(f"{BASE_URL}/audio/generations", headers=headers, json=payload)
            resp.raise_for_status()
            created = resp.json()
            data = created.get("data") if isinstance(created.get("data"), dict) else created
            task_id = data.get("id") or data.get("task_id")
            if not task_id:
                raise RuntimeError(f"Missing task_id in audio response: {created}")
            receipt.write_text(json.dumps({"task_id": task_id, "fingerprint": fingerprint}, indent=2), encoding="utf-8")

        poll_headers = {"Authorization": f"Bearer {API_KEY}"}
        while True:
            st = client.get(f"{BASE_URL}/audio/tasks/{task_id}", headers=poll_headers)
            st.raise_for_status()
            sbody = st.json()
            sdata = sbody.get("data") if isinstance(sbody.get("data"), dict) else sbody
            status = str(sdata.get("status", "")).lower()

            if status in {"completed", "succeeded", "success"}:
                meta = sdata.get("metadata") if isinstance(sdata.get("metadata"), dict) else {}
                audio_url = meta.get("direct_url") or sdata.get("audio_url") or sdata.get("url")
                if not audio_url:
                    raise RuntimeError(f"Audio task {task_id} completed without audio_url: {sdata}")
                dl = client.get(audio_url, follow_redirects=True, timeout=120.0)
                dl.raise_for_status()
                dest.parent.mkdir(parents=True, exist_ok=True)
                tmp = dest.with_suffix(dest.suffix + ".part")
                tmp.write_bytes(dl.content)
                tmp.replace(dest)
                receipt.unlink(missing_ok=True)
                return dest

            if status in {"failed", "error", "cancelled", "canceled"}:
                receipt.unlink(missing_ok=True)
                raise RuntimeError(f"Audio task {task_id} {status}: {sdata.get('error') or sdata.get('message')}")

            time.sleep(5)
```

---

## 5. Broadcast-Grade FFmpeg Mastering: Sidechain Ducking + `-14 LUFS` Loudnorm

Once you have three local files — your silent AI video (`clip.mp4`), your narration track (`voice.wav` or `dub.mp3`), and your instrumental score (`bgm.mp3`) — avoid naive `amix=inputs=2`. Naive summing pushes combined peaks into hard clipping and buries spoken dialogue under drums and synth pads.

Instead, wire an FFmpeg **`sidechaincompress`** filtergraph:
- Split the narration into two copies (`[vo_mix]` and `[vo_sc]`).
- Attenuate the raw BGM bed to `-10 dB` (`volume=0.32`), then feed `[vo_sc]` into `sidechaincompress` so the music automatically ducks another `10–12 dB` within `30ms` whenever speech begins and smoothly releases over `300ms` during pauses.
- Sum `[vo_mix]` + `[bgm_ducked]`, apply EBU R128 loudness normalization (`loudnorm=I=-14:TP=-1.5:LRA=11` — the sweet spot for YouTube, TikTok, and Instagram Reels), and mux directly onto the video with `-c:v copy` (zero video re-encoding loss!).

```python
import subprocess
from pathlib import Path


def master_audio_onto_video(
    *,
    video_mp4: str | Path,
    voice_audio: str | Path,
    bgm_audio: str | Path,
    output_mp4: str | Path,
) -> Path:
    """Sidechain-duck BGM under narration, normalize to -14 LUFS, and mux without re-encoding video."""
    filter_complex = (
        "[1:a]aresample=48000,aformat=channel_layouts=stereo,asplit=2[vo_mix][vo_sc];"
        "[2:a]aresample=48000,aformat=channel_layouts=stereo,volume=0.32[bgm_bed];"
        "[bgm_bed][vo_sc]sidechaincompress="
        "threshold=0.02:ratio=6:attack=30:release=300:makeup=1[bgm_ducked];"
        "[vo_mix][bgm_ducked]amix=inputs=2:duration=first:dropout_transition=2:normalize=0,"
        "loudnorm=I=-14:TP=-1.5:LRA=11[master]"
    )

    cmd = [
        "ffmpeg", "-y",
        "-i", str(video_mp4),
        "-i", str(voice_audio),
        "-stream_loop", "-1", "-i", str(bgm_audio),
        "-filter_complex", filter_complex,
        "-map", "0:v:0",
        "-map", "[master]",
        "-c:v", "copy",
        "-c:a", "aac", "-b:a", "192k", "-ar", "48000",
        "-movflags", "+faststart",
        "-shortest",
        str(output_mp4),
    ]
    subprocess.run(cmd, check=True)
    return Path(output_mp4)
```

Notice `-stream_loop -1` on the BGM input paired with `-shortest`: if your video is longer than a short instrumental loop, FFmpeg loops the bed cleanly and trims the master right at the video's final frame without re-encoding a single video pixel.

![Live 5-Model Audio Catalog and Zero-Subscription Integration Paths](https://raw.githubusercontent.com/wyun100/ai-video-mcp-cookbook/main/assets/2026-12-21/body_03_detail_en.png)

---

## 6. Running Video, Voice, Dubbing & Music Under One Pay-As-You-Go Key

The biggest hidden tax of building multi-modal creative pipelines is account sprawl — paying separate monthly subscriptions for a video generator, a TTS provider, a dubbing API, and a music platform.

Everything shown in this article runs through one OpenAI-compatible + native gateway key:
- **Python / Node REST**: Point `LXMONE_API_KEY` at `https://lxmone.xyz` to access all 5 live audio models (`suno-v5.5`, `minimax-music-3`, `seed-audio-1.5`, `seed-tts-3.0`, `gemini-3.8-flash-tts`) alongside 48+ video models (`seedance2.5-720s`, `wan3.0-video`, `minimax-h3-8s`, `pixverse-v7`, `kling-4.5-preview`) and 24 image models (`seedream-5.5`, `gpt-image-2.6`, `Midjourney-v8.2`).
- **Claude Code / Cursor / Cline (MCP Server)**: Run `npx -y lxmone-mcp-server` ([wyun100/lxmone-mcp-server](https://github.com/wyun100/lxmone-mcp-server)) — its built-in audio tools already wrap Gemini 24kHz PCM->WAV headers, poll Seed Audio/TTS tasks, and enforce 600s zero-retry timeouts for Suno v5.5 & MiniMax Music 3.
- **Live Zero-Auth Model Catalog & Docs**: [https://lxmone.xyz/api/v1/docs/model-catalog](https://lxmone.xyz/api/v1/docs/model-catalog) · [https://lxmone.xyz/docs](https://lxmone.xyz/docs)
- **Pay-As-You-Go API Key**: [https://lxmone.xyz/register](https://lxmone.xyz/register) (zero monthly subscription; top up via Alipay from 10 CNY or on-chain USDT/USDC from $2).

*Disclosure: I maintain `lxmone.xyz`, `lxmone-mcp-server`, and `ComfyUI-WanYou-API`. All endpoints, input limits, PCM formats, and timeout contracts in this article were verified directly against the live zero-auth `/api/v1/docs/model-catalog` endpoint.*
