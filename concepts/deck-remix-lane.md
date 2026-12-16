---
title: Deck Remix Lane — ACE-Step 1.5 remixes unlocked with the master
created: 2026-12-16
updated: 2026-12-16
type: concept
tags: [music, model, inference]
sources: [raw/articles/ace-step-15-model-2026.md, raw/articles/runpod-gpu-pricing-2026-12.md]
confidence: medium
contested: false
contradictions: []
---

# Deck Remix Lane — ACE-Step 1.5 remixes unlocked with the master

## The directive (2026-12-16, Coupe)

Once the master track is unlocked (all 18 stems placed — see [[ballademix-daw-svg-leverage]] for the
game rule and commit `c11472b`), a **remix lane unlocks**. The user describes the remix; ACE-Step 1.5
takes the lyric stems in the looped region and creates a new remix, **saved into its own arrangement**.
Run on RunPod GPU; the first remix is free with the unlock, additional remixes are sold.

## Grounding in the shipped engine (cited by symbol — `index.html` is edited constantly)

| Add | Mechanism already in the engine | New work |
|---|---|---|
| Source audio for ACE | `renderExport()` renders any lane/loop window to MP3/WAV offline (CREATE MIX, lane E) — the loop region (`loopStart/loopEnd`) is exactly the input window | render lyric stems only, ship FLAC to the worker |
| Unlock gate | `masterUnlocked()` / `solvedCount()` / `SCORE_MAX`, `refreshScore()` transitions, master lane label flips | remix lane row, sealed until `masterUnlocked()` true |
| Remix saved as own arrangement | IndexedDB presets (`initPresets`, `saveArrangement`, `loadArrangement`, `arrRef`) — arrangement = a named deck state | store remix metadata + audio blob path alongside the arrangement |
| Capacity to play it back | normal lane scheduling (`scheduleFrom`), clips (`t.clips`) | remix audio lands as a clip on the remix lane at `loopStart` |
| Selling extra remixes | stems-shop licensing (M-NFT gate, Stripe webhook `/api/stripe/webhook`) per [[the-deck-catalog-saas-structure]] | a remix-credit product + webhook grant |

## Flow

1. User places all 18 stems → master unlocks → **remix lane unlocks** (sealed lane flips to active).
2. First remix is **free** (the unlock reward / acquisition spend). User types a description
   ("West Coast boom-bap flip, heavier drums"), sets the loop (default: current loop region).
3. Deck renders the lyric stems (the 17A/17B always-on bed and/or solved stems' master slices) in the
   loop region → FLAC upload to a **RunPod Serverless ACE-Step 1.5 worker**.
4. Worker runs **Cover** (`reference_audio` = loop render, `caption` = user description,
   `bpm` = 90, `duration` = loop length, `audio_cover_strength` ~0.7). Repaint is the fallback
   for "keep everything, change just this section".
5. FLAC returns → deck decodes it → saved as its **own arrangement** ("remix #1 — boom-bap flip")
   and placed on the remix lane at `loopStart` for instant A/B against the original.
6. Additional remixes draw from **remix credits**: buy credits (Stripe/Solana, same rails as stem
   licenses) or earn them.

## Cost per remix (computed 2026-12-16)

| Scenario | GPU sec | Cost |
|---|---|---|
| A100 80 GB serverless, warm (90 s) | 90 | **$0.075** |
| A100 serverless, long remix (180 s) | 180 | **$0.15** |
| RTX 4090 serverless, warm/cold (180/360 s) | — | $0.07–$0.13 |
| A100 pod (120 s) | 120 | $0.07 |

All-in with storage/egress: **~$0.08–$0.40 per remix**. Sell at **$5–$10** → 95%+ margin.
The free first remix costs at most ~$0.40 — cheap acquisition for the hardest win in the funnel.
Cold start is the real UX risk: keep weights on a RunPod network volume and prefer one warm
worker when traffic exists; serverless flex still scales to zero at idle.

## Build order (cheapest first)

1. **Worker container + proof — DONE 2026-12-16.** Worker code at `REPOS/ace-remix-worker`
   (RunPod serverless handler, Dockerfile, deploy script; commit `6a5022f` + src_audio fix).
   Proof run the same day on the ACE-Step HF Space (free, no key): a 4-bar loop render from the
   live deck (`bzrlnx-mix-bar1-bar5.mp3`, 171 KB) + caption "boom bap hip hop remix" →
   694 KB FLAC, 48 kHz stereo, 10.68 s, generated in 54.6 s, RMS 0.201 → 0.219 (new arrangement).
   Verified on the live API: cover mode reads the **src_audio** field, mode value is lowercase
   `cover`. Remaining for this step: the RunPod deploy itself — **blocked on a RUNPOD_API_KEY**
   (none in env, vault, or repo config).
2. **Deck UI** — remix lane row gated on `masterUnlocked()`; caption input; status/progress; play the result.
3. **Arrangement save** — remix audio + caption + seed stored with the arrangement in IndexedDB.
4. **Credits** — free-first-remix flag per wallet/session; Stripe product + webhook grant for extra credits.
5. **LoRA upsell** (later) — train a style LoRA from the artist's own songs as a premium tier.

## Open decisions (defaults stated)

- **Which stems are "the lyric stems"?** Settled 2026-12-16 (Coupe): whatever is audible live in the
  loop region — i.e. the `renderExport()` mix of the loop, effMuted respected. No lane-picking.
- **SOLVE counts toward the unlock** (shipped in `c11472b`) — so the free remix is one SOLVE away.
  Default: keep; the credit costs ≤ $0.40.
- **Remix length**: loop region only (10 s–2 min), default 4–8 bars at 90 BPM. Full-song remixes later.
- **fal.ai vs RunPod**: fal.ai hosts ACE-Step 1.5 as an API (no GPU to manage) — default RunPod
  serverless for margin control; fal.ai as the launch fallback if the worker slips.

## Related

- [[ace-step-15]] — the model: modes, VRAM tiers, serving, LoRA
- [[gpu-generation-endpoints]] — the server-side endpoint pattern
- [[the-deck-saas-platform]] — the product and its selling surface
- [[the-deck-catalog-saas-structure]] — stem/master/bundle pricing the credits extend
- [[ballademix-daw-svg-leverage]] — the unlock game rule this lane hangs off
