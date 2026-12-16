---
title: ACE-Step 1.5 — open-source music foundation model
created: 2026-12-16
updated: 2026-12-16
type: entity
tags: [model, inference, fine-tuning]
sources: [raw/articles/ace-step-15-model-2026.md, raw/articles/runpod-gpu-pricing-2026-12.md]
confidence: medium
contested: false
contradictions: []
---

# ACE-Step 1.5

**ACE-Step v1.5** (ACE Studio + StepFun, **MIT license**, arXiv:2602.00744) is a hybrid
reasoning-diffusion music model: an LM planner turns a plain user description into a full song
blueprint (metadata, lyrics, captions via Chain-of-Thought) and a DiT renderer synthesizes the
48 kHz stereo audio^[raw/articles/ace-step-15-model-2026.md]. Quality sits between Suno v4.5 and
v5; speed is the headline — under 2 s per full song on A100, under 10 s on an RTX 3090, in
under 4 GB VRAM offloaded (2B DiT). The XL 4B DiT needs >=12 GB offloaded / >=20 GB recommended.

## The task modes (why this model, for remixing)

| Mode | What it does | Remix-lane use |
|---|---|---|
| **Cover** | Restyles an existing track from `reference_audio` + new caption; `audio_cover_strength` trades faithfulness vs. change | The main remix path: loop stem render in, description out |
| **Repaint** | Rebuilds one section in place (`repainting_start/end`) | Regenerate just the loop region, keep the rest |
| **Vocal2BGM / Complete Track** | Builds accompaniment around a vocal/solo | Lyric-stem-first remixes |
| **Stem Extract** | Isolates stems from a finished mix | Pulling the lyric stem out of the master loop |
| **Add Layer** | Adds instruments one at a time | Growing a remix iteratively |
| **Understand** | Extracts BPM/key/caption from audio | Auto-filling the remix form from the loop |

## Serving

- **Python API** `generate_music(GenerationParams, GenerationConfig)`; **REST** via
  `uv run acestep-api` (port 8001); Gradio UI; ComfyUI native. Weights `ACE-Step/Ace-Step1.5` on HF.
- **Turbo** (8 steps, guidance-distilled) is the cost pick; **XL-SFT** the quality pick.
- **LoRA** from a few songs captures an artist's style — ~1 hr on a 3090 — a premium upsell
  (your sound, remixed your way), separately priced from per-remix generation.

## What it costs to run

RunPod serverless (scale-to-zero, per-second billing): A100 80 GB **$2.99/hr**, RTX 4090
**$1.34/hr**, 48 GB class $1.89/hr^[raw/articles/runpod-gpu-pricing-2026-12.md]. At a realistic
90–180 s of warm worker time per remix that is **$0.07–$0.15**; cold starts roughly double it.
Pods are cheaper per hour (4090 $0.89, A100 $2.09) but don't scale to zero.
Full cost model and pricing: [[deck-remix-lane]].

## Related

- [[deck-remix-lane]] — the Ballademic DAW remix lane design built on this model
- [[gpu-generation-endpoints]] — the server-side endpoint pattern for running models like this
- [[runpod-flash]] — RunPod's serverless SDK (the team's existing RunPod knowledge)
- [[the-deck-saas-platform]] — the product the remix lane ships in
