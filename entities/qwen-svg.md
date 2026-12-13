---
title: Qwen-SVG — Qwen VLMs fine-tuned for SVG code generation
created: 2026-12-13
updated: 2026-12-13
type: entity
tags: [model, inference, fine-tuning]
sources: [raw/articles/qwen-svg-omnisvg-2025.md, raw/articles/qwen-svg-introsvg-2026.md, raw/articles/qwen-svg-landscape-2025-2026.md]
confidence: medium
contested: false
contradictions: []
---

# Qwen-SVG

**"Qwen-SVG" is not one model.** It is a family of Qwen vision-language models (VLMs) fine-tuned to emit
Scalable Vector Graphics code — the text-to-SVG / image-to-SVG / SVG-editing task. The 2025–26 research cycle
converged on one recipe: take a Qwen2.5-VL or Qwen3-VL backbone, add an SVG-aware tokenizer or rendering-feedback
training, and the specialized small model beats frontier generalists (GPT-4o, Qwen3-VL-235B) on SVG tasks^[raw/articles/qwen-svg-landscape-2025-2026.md].

## The models that matter

| Model | Backbone | Size / VRAM | Standout |
|---|---|---|---|
| [[qwen-svg]] OmniSVG-3B | Qwen2.5-VL-3B-Instruct | 8.49 GB / ~17 GB | SVG tokenizer, 5-command grammar (M/L/C/A/Z), up to ~30k tokens, MMSVG-2M dataset, Apache 2.0 |
| IntroSVG-Qwen2.5-VL-7B | Qwen2.5-VL-7B-Instruct | ~7–8B | CVPR 2026; generate→render→critique→correct self-refinement loop; SFT+DPO on SVG-1M |
| StarVector | CLIP + StarCoder | 1B+ | Predecessor; SVG-Stack 2M; vLLM-servable on HF |
| Qwen3-VL-8B Gym | Qwen3-VL-8B | 8B-class | RLRF (rendering-feedback GRPO); beats GPT-4o on VectorGym |
| LottieGPT | Qwen2.5-VL | — | Emits editable **Lottie JSON animations**, not just static SVG |
| vinoku89/svg-code-generator | Qwen3-0.6B (text-only) | CPU-feasible | Tiny icon-gen option when no GPU exists |

## What the format buys (vs raster)

- **Resolution independence + editability** — one `.svg` file renders crisp on a 375px phone and a 4K billboard,
  and stays editable as paths/curves instead of pixels. That is the whole value prop for design assets.
- **Compact, themeable, DOM-native** — inline SVG in HTML is styled with CSS, animated with SMIL/CSS, and
  ~1–10 KB for an icon vs ~50 KB+ for a PNG at 3x. Fits a dependency-free, vanilla-JS stack perfectly.
- **The cost:** coordinate hallucination (mitigated by the SVG tokenizer), imperfect in-SVG text rendering,
  and every output needs a render-check + human pass. License note: OmniSVG/IntroSVG are Apache 2.0;
  the MMSVG training dataset is CC BY-NC-SA (non-commercial) — fine for internal assets, check before
  selling generated art commercially.

## How to run it

Generation is a **server/GPU-side batch step**, never in-browser: 3B needs ~17 GB VRAM and 4–83 s per asset
depending on token count^[raw/articles/qwen-svg-omnisvg-2025.md]. Ship the resulting static `.svg` files to the
web tier. The wiki's own GPU-endpoint pattern ([[gpu-generation-endpoints]]) is the natural host — e.g. a
RunPod endpoint serving OmniSVG-3B or the IntroSVG refinement loop, called from an admin "generate asset" flow.

## Related

- [[ballademix-daw-svg-leverage]] — what this family can (and cannot) do for the Ballademic DAW
- [[the-deck-saas-platform]] — the product the DAW work ships in
- [[gpu-generation-endpoints]] — the server-side endpoint pattern for running models like these
