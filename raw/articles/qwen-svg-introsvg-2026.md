---
source_url: https://huggingface.co/gitcat404/IntroSVG-Qwen2.5-VL-7B
ingested: 2026-12-13
sha256: 4d6a44054e09a0eed438329fc0312dbc67e144ccd2c918f75d27878a35dc0ae6
media_type: article
---

# Qwen-SVG source: IntroSVG-Qwen2.5-VL-7B (Hugging Face model card, extracted 2026-12-13)

Accepted by CVPR 2026. Generates SVG code directly from natural language descriptions.

## Model
- Base: Qwen/Qwen2.5-VL-7B-Instruct (~7B params, listed as 8B on HF). License Apache 2.0.
- Training: SVG-1M custom corpus (~1M samples). SFT (curriculum + CoT) then DPO. Mixed data: direct generation,
  correction pairs, critique pairs (rendered SVG + feedback).
- Defining feature: introspective generator-critic loop — one model alternates generator / critic roles.
  Inference: generate -> render (cairosvg) -> critique/score -> correct, iteratively, no external evaluator.

## Use / limits
- Serving recommended via lmdeploy (`lmdeploy serve api_server ... --tp 4`); transformers quick-start also given.
- Training used 8x NVIDIA A800 via LLaMA-Factory.
- Limits: visual complexity ceiling (dense scenes simplify), imperfect text rendering inside SVG
  (font substitution/kerning), latency trade-off of the refinement loop, English-dominant prompts,
  requires working cairosvg/Cairo for the critic stage.
- Paper: arXiv:2603.09312 (Wang et al., 2026).
