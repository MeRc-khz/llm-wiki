---
title: Ballademic DAW × Qwen-SVG — leverage assessment
created: 2026-12-13
updated: 2026-12-13
type: concept
tags: [music, model, inference]
sources: [raw/articles/qwen-svg-omnisvg-2025.md, raw/articles/qwen-svg-introsvg-2026.md, raw/articles/qwen-svg-landscape-2025-2026.md]
confidence: medium
contested: false
contradictions: []
---

# Ballademic DAW × Qwen-SVG — leverage assessment

## One-line verdict

**SVG is a visual/UI layer for the DAW, not an audio layer.** [[qwen-svg]] models generate vector graphics —
they know nothing about stems, MIDI, BPM, or waveforms. The leverage is real but it is in **marketing,
merch, and UI polish**, not in the engine.

## Current state (grounded in the shipped code, 2026-12-13)

- The Deck (`/var/www/ballademicz/html/daw/`, repo `MeRc-khz/ballademix`) contains **zero SVG**: no `<svg>`
  elements in any HTML, no `createElementNS` in `lib/*.js`. Every visual — timeline lanes, waveform trim,
  pad grids, H.O.R.S.E. — is **Canvas 2D**. (Cited by symbol; this tree is edited constantly.)
- The storefront landing (`/`) already uses "SVG grain" as CSS texture, and its hero art is raster
  (`ep/*.jpg` — the actual EP CD art, wordmark cropped from the insert).

## What SVG generation unlocks, cheapest first

| # | Use | Why it fits | Cost |
|---|---|---|---|
| 1 | **UI icon/knob/pad artwork** — inline SVG icons, deck knobs, pad glyphs generated once, shipped static | DAW is dependency-free vanilla JS; inline SVG is CSS-themeable, tiny, crisp at mobile breakpoints | One GPU batch (OmniSVG-3B / HF Spaces), human review pass |
| 2 | **Image-to-SVG vectorization of the EP art** — wordmark, CD face, insert art → scalable merch, NFT art, landing hero | OmniSVG image-to-SVG mode; solves "raster art doesn't scale to billboard/merch" | One batch + render-check; **check MMSVG CC BY-NC-SA** before commercial resale of generated variants |
| 3 | **Waveform/arrangement as SVG paths** — admin trim waveform + shareable "my mix" cards exported as vector | Peaks are already computed in the admin; emitting a `<path>` is a small format change; crisp zoom/print | Small code change, no model needed at runtime |
| 4 | **Animated vector visualizer** — Lottie JSON (via [[qwen-svg]] LottieGPT) for pad animations / playing-state visuals | Editable, resolution-independent motion; no video encode pipeline | Requires LottieGPT eval; lottie-web runtime |
| 5 | **Prompt-to-merch pipeline** — text-to-SVG for SvgDad/streetwear drops (see [[svgdad]]) | Same batch step as #1, different storefront | Same GPU batching |

## What NOT to do

- **No in-browser inference.** 3–8B VLMs do not belong in the Deck page budget. Generate offline, ship static files.
- **Not for audio.** Stems, drum patterns, and commentary are WebAudio/MP3/MIDI — SVG models contribute nothing.
- **Not for in-SVG text** without review — wordmarks/typography render imperfectly (font substitution, kerning);
  vectorize the *actual* graffiti tag from the insert instead of generating letterforms.

## Build order (cheapest first)

1. Generate a small icon set with OmniSVG-3B (HF Spaces demo) → inline into one deck panel → verify headless.
2. Vectorize the EP wordmark/CD art (image-to-SVG) → use on landing hero + merch mockups.
3. Add SVG-path export to the admin waveform trim (pure code, no model).
4. Evaluate LottieGPT for an animated visualizer only if 1–3 land.

## Related

- [[qwen-svg]] — the model family behind this assessment
- [[the-deck-saas-platform]] — the Deck product and its selling surface
- [[ballademix-reassembly-deck]] — the engine the Deck runs on
- [[svgdad]] — the streetwear storefront that shares the merch pipeline
- [[gpu-generation-endpoints]] — how to host the generation step server-side
