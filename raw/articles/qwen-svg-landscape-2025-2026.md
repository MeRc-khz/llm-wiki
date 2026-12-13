---
source_url: https://arxiv.org/abs/2504.06263
ingested: 2026-12-13
sha256: 7129d76212ef0c11a8a100760176133abe17fe343b992dbe41f268a95352a9b6
media_type: article
---

# Qwen-SVG landscape: related models and benchmarks (search synthesis, extracted 2026-12-13)

"Qwen-SVG" is not one model; it is a family of Qwen vision-language models fine-tuned to emit SVG code.

- StarVector (arXiv:2312.11556): predecessor. CLIP image encoder + adapter + StarCoder LLM; Image-to-SVG and
  Text-to-SVG; trained on SVG-Stack (2M+ real-world SVGs). HF: starvector/starvector-1b-im2svg (vLLM-servable).
- UniSVG (arXiv:2508.07766): unified dataset (Image2SVG / Text2SVG 91k pairs / SVG understanding). Fine-tuned
  Qwen2.5-VL beats open baselines, excels at generation; includes human-in-the-loop SVG editing demo.
- SVGThinker (arXiv:2509.24299): reasoning-driven text-to-SVG; sequential annotations of primitives.
- VectorGym (arXiv:2603.29852): 4-task benchmark (Sketch2SVG, SVG Edit, Text2SVG, SVG Captioning) + RLRF
  (Reinforcement Learning from Rendering Feedback, GRPO). Fine-tuned Qwen3-VL-8B Gym beats GPT-4o overall
  (66.05 vs 64.93) and Qwen3-VL-235B (62.32) — specialized small models beat frontier generalists here.
- GeoSVG-RL (arXiv:2605.25447): layout-plan-then-code; base Qwen2.5-Coder-7B-Instruct.
- LottieGPT (arXiv:2604.11792): Qwen2.5-VL fine-tune emitting editable Lottie JSON vector *animations*
  (10M SVG + 660K AE resources); beats OmniSVG/StarVector on static SVG generation.
- Rendering-Aware RL (arXiv:2505.20793): SFT+RL on Qwen2.5-VL/Qwen3 from rendering feedback.
- Tiny text-only option: vinoku89/svg-code-generator (merged Qwen3-0.6B, fp16) — CPU-feasible icon generation.
