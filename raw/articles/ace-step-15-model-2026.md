---
source_url: https://arxiv.org/abs/2602.00744
ingested: 2026-12-16
sha256: 143631b06d8aeb30900dd20b2403749320599ab99db345e49b92efb2a8913068
media_type: article
---

# ACE-Step 1.5 source: technical report + GitHub (extracted 2026-12-16)

ACE-Step v1.5 (ACE Studio + StepFun, MIT license) is a hybrid reasoning-diffusion music foundation model:
an LM planner (Qwen3-based text encoder; acestep-5Hz-lm 0.6B/1.7B/4B) expands user queries into song
blueprints (metadata, lyrics, captions via Chain-of-Thought) guiding a Diffusion Transformer (DiT)
renderer over an AutoencoderOobleck VAE (25 Hz stereo latents). 48 kHz stereo, 10 s to 10 min.

## Speed / VRAM
- Under 2 s per full song on A100, under 10 s on RTX 3090 (0.5-10 s on A100 depending on think mode & steps).
- Runs with under 4 GB VRAM offloaded (2B DiT ~4.7 GB bf16). XL 4B DiT ~9 GB: >=12 GB with offload+INT8,
  >=16 GB offload, >=20 GB without offload (recommended), >=24 GB full quality.
- Variants: base / sft / turbo (guidance-distilled, 8 steps, no CFG). Quality between Suno v4.5 and v5.

## Task types that matter for remixing
- Cover generation: restyle an existing track from reference_audio + new caption (audio_cover_strength).
- Repaint: rebuild one section in place (repainting_start/end) — local regeneration.
- Vocal2BGM / Complete Track: build accompaniment around a vocal or solo instrument.
- Stem Extract / Track Separation: isolate stems from a finished mix.
- Add Layer: multi-track generation, one instrument at a time.
- Text2Music with lyrics (structured [verse]/[chorus] tags), BPM/key/time-signature control, seed.
- Understand Music: extract BPM/key/caption from audio. LoRA from a few songs captures an artist style.

## Serving
- Python API: AceStepHandler + LLMHandler + generate_music(GenerationParams, GenerationConfig).
  REST API server: `uv run acestep-api` (port 8001). Gradio UI: `uv run acestep` (7860).
  ComfyUI native. Weights: ACE-Step/Ace-Step1.5 on HF (acestep-v15-base/sft/turbo, xl-*).
- Paper: arXiv:2602.00744 (2026).
