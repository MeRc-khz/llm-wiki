---
source_url: https://huggingface.co/OmniSVG/OmniSVG
ingested: 2026-12-13
sha256: 0268470a7c34393fde020164d489c84caabb42ab20106f22da82ec6d3d66e09a
media_type: article
---

# Qwen-SVG source: OmniSVG (Hugging Face model card, extracted 2026-12-13)

OmniSVG is the first family of end-to-end multimodal SVG generators that leverage pre-trained Vision-Language
Models (VLMs), capable of generating complex and detailed SVGs, from simple icons to intricate anime characters.
It also introduces MMSVG-2M, a multimodal dataset with two million richly annotated SVG assets, plus a
standardized evaluation protocol (MMSVG-Bench).

## Model
- OmniSVG-3B: base Qwen/Qwen2.5-VL-3B-Instruct, finetuned. 8.49 GB weights. Updated 2025-07-21.
- Architecture: Qwen2.5-VL with an SVG tokenizer. SVG commands + coordinates are parameterized into discrete
  tokens, decoupling structural logic from low-level geometry; sequences up to ~30k tokens.
- Simplified SVG grammar: 5 commands — Move To (M), Line To (L), Cubic Bezier (C), Elliptical Arc (A), ClosePath (Z).
- Tasks: Text-to-SVG, Image-to-SVG, Character-Reference SVG.

## Inference (measured, CUDA)
- OmniSVG-3B needs ~17 GB GPU memory. Time per 256/512/1024/2048/4096 SVG tokens: 4.08 / 8.68 / 18.07 / 37.51 / 82.70 s.
- Run: `python inference.py --input_dir ./examples --output_dir ./output --task_type image-to-svg/text-to-svg --weight_path ./pretrained_models/OmniSVG-3B`
- Env: Python 3.10, torch 2.3.0+cu121, Cairo system lib (for CairoSVG). Gradio demo via `python app.py`.

## License
- OmniSVG code/weights: Apache 2.0. MMSVG dataset: CC BY-NC-SA 4.0.
- Paper: arXiv:2504.06263 (Yang et al., 2025, v3 2025-12-01).
