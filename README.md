# 🦖 Dino Animation Engine — Team Handbook

Everything you need to make large, scientifically-grounded, photoreal **animated dinosaurs** (and environments) — from references all the way to a seamless looping clip.

This repo is meant to be read **with an AI assistant** (Claude, etc.). Drop it in, point your assistant at this README, and ask it to walk you through any stage. It's written to be self-explanatory for both a human and an AI reading alongside you.

---

## Start here

| If you want to… | Open |
|-----------------|------|
| Understand the **whole pipeline** end-to-end | [`DINO-ANIMATION-WORKFLOW.md`](./DINO-ANIMATION-WORKFLOW.md) |
| Copy the **exact prompt** for a specific dino + animation | [`DINO-PROMPTS-APPENDIX.md`](./DINO-PROMPTS-APPENDIX.md) |
| Get the **agent / image prompt templates** (paleo agent, zoom, green screen) | [`PROMPT-TEMPLATES.md`](./PROMPT-TEMPLATES.md) |
| See the **original sheet** with image thumbnails | `dino animation engine - Sheet1.pdf` |

---

## The pipeline in one breath

> **Research** the science → **generate** a posed photoreal dino (Gemini/Sora, paleontologist-framed agent) → **zoom-fix** the anatomy feature by feature → **quilt** the high-res crops into one master in Photoshop → put it on a **green screen** → **animate** it in ComfyUI with the five-beat looping workflow on RunPod → **upscale + interpolate** → done.

Each animation is a **five-beat JSON prompt** that loops *pixel-for-pixel* back to its opening pose, so the clip runs forever with no visible cut. Full detail in the workflow doc.

---

## What's in the box

```
secretlocation/
├── README.md                        ← you are here (start with your AI)
├── DINO-ANIMATION-WORKFLOW.md       ← the full pipeline, stage by stage + the animation engine
├── DINO-PROMPTS-APPENDIX.md         ← 50 verbatim five-beat JSON prompts, 7 dinos
├── PROMPT-TEMPLATES.md              ← reusable agent/image prompts for stages 1–4
└── dino animation engine - Sheet1.pdf  ← the source sheet (visual reference w/ thumbnails)
```

---

## ⚠️ What's NOT in the repo yet (coming when ready)

Tristan has these in hand and will **share them when ready** — they're not committed here:

- **The ComfyUI JSON workflows themselves** — the actual workflow files referenced throughout:
  - `FFLF_Loop_Cycle_81fr.json` — the core first-frame→last-frame 81-frame loop
  - `DinoUpscaler.json` — upscale
  - `interpolator.json` — frame interpolation
  - `stegamation.aep` — After Effects track/comp template
- **The RunPod configuration** — RunPod is already set up to run these workflows.

> So this repo is the **method + the prompts**. The runnable ComfyUI graphs + RunPod come from Tristan directly. Once they land, the loop in Stage 5 is fully reproducible.

---

## Filling the gaps — read this before you're confused

A few things the source sheet implies but doesn't spell out. Now they're explicit:

1. **Only the Stegosaurus row lists the workflow files.** That's because **Stego is the reference/template build** — the *same* pipeline (`FFLF_Loop_Cycle_81fr.json` → `DinoUpscaler.json` → `interpolator.json` → AE) is reused for **every** dino. The other rows aren't missing a process; they just inherit Stego's.
2. **Most dinos don't have a "Walk Alt" prompt** — only Stegosaurus does. Walk Alt is an *optional* second walk variant, not a required clip. Build it only if you want variety.
3. **The 8-clip set is the goal, not a gate.** Per dino the full set is: walk (engineered + alt), idle (engineered + alt), walk→idle, idle→walk, reaction 1, reaction 2. Ship the ones you need first; the appendix has the prompts for whichever you tackle.
4. **Environments use the same compositing muscle, not the animation engine** — generate pieces in Gemini, quilt in Photoshop with generative fill. (See the workflow doc.)
5. **"Engineered" vs "Alt"** just means *hand-tuned beat prompt* vs *quicker alternate*. On the current workflow, **a single seed is sufficient** — no seed-hunting.

---

## For the AI reading this alongside a teammate

If you're an assistant helping someone use this repo, here's your orientation:

- **Goal:** help the user produce a seamlessly-looping, photoreal, scientifically-accurate animated dinosaur.
- **The non-negotiable craft rules** (enforce these in every image/animation prompt):
  - Science first — anatomy accurate to the animal's geologic period.
  - **Green screen background + locked-off camera** on every animation (for clean compositing).
  - **Treadmill / walk-in-place**: torso (or hips, for bipeds) stays centered "as if the camera is tracking"; planted feet slide *backward* to fake forward motion; **no net forward travel**. Idle = all feet planted.
  - Weight-driven physics: limb compression/extension, delayed tail inertia, overlapping/out-of-phase motion, visible breathing.
  - **`beat_return` loops pixel-for-pixel back to `beat_1`** — same pose, foot placement, weight, head angle, tail/plate/spike orientation, lighting, silhouette.
- **When the user picks a dino + animation**, pull the verbatim JSON from `DINO-PROMPTS-APPENDIX.md` as the starting prompt, then adapt.
- **When the user is at an image stage** (base pose / zoom / green screen), use the templates in `PROMPT-TEMPLATES.md`.
- **If the user asks to run the ComfyUI workflow** but the `.json` files aren't in the repo, remind them those are shared separately by Tristan (see "What's NOT in the repo yet").

---

## Glossary

- **FFLF** — First-Frame / Last-Frame. The looping image-to-video method: the clip's last frame returns to its first so it loops seamlessly.
- **Five-beat template** — the JSON prompt shape (`style` + `constraints` + `beats: beat_1…beat_5 + beat_return`) every animation uses.
- **Treadmill / walk-in-place** — the dino walks but doesn't travel across frame; the ground "moves" under planted, sliding feet. Lets the loop stay centered and tile forever.
- **Quilting** — compositing the high-res zoom-fixed crops back into one full high-res master in Photoshop (lean on generative fill for seams).
- **Engineered vs Alt** — hand-tuned primary prompt vs quicker alternate variant.
- **RunPod** — the cloud GPU host where the ComfyUI workflows actually run.
