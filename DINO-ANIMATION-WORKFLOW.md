# How to Make a Large Animated Dino — Workflow Guide

A step-by-step for building scientifically-grounded, photoreal animated dinosaurs (and environments) from scratch. Follow it top to bottom. Each stage feeds the next.

**The shape of it:** Research → Generate a posed dino → Zoom-fix the anatomy → Quilt a high-res master in Photoshop → Green-screen it → Animate in ComfyUI → Final animation.

> **New here?** Start with [`README.md`](./README.md). Copy-paste prompts for stages 1–4 are in [`PROMPT-TEMPLATES.md`](./PROMPT-TEMPLATES.md); the verbatim per-dino animation prompts are in [`DINO-PROMPTS-APPENDIX.md`](./DINO-PROMPTS-APPENDIX.md).

---

## Stage 0 — Gather your resources first

Before generating anything, collect the reference. This is what keeps the dino *real* instead of a generic AI lizard.

- Skeletal references / bone diagrams
- Paleo art (multiple artists — cross-check, don't trust one)
- Scientific reference: posture, scale, skin/feather coverage, proportions
- Any specific notes on the species you're building

> **Why this matters:** everything downstream is only as accurate as what you feed the first agent. Garbage refs = a dino that looks wrong and can't be fixed later.

---

## Stage 1 — Generate the base pose (low-res)

1. Spin up an agent and frame it as a **paleontologist / archaeologist** — its job is to reconstruct the animal from science, not to "make cool art."
2. Hand it the references from Stage 0.
3. Ask it to produce a **photoreal image based on the science and the reference.**
   - **Primary tool: Gemini.** Fallback: **Sora.**
4. You'll get back a **pose**. It will be **lower resolution** — that's expected and fine. This is your *base*, not your final.

**Output of this stage:** one low-res photoreal pose you're happy with on shape/posture.

---

## Stage 2 — Zoom in and fix the anatomy

The base is low-res and the anatomy won't be perfect. We fix it piece by piece.

1. Take the low-res base as the **source image**.
2. Ask Gemini (or Sora) to **zoom in on a specific feature** — head, hands/claws, hips, feet, tail, skin texture, etc.
3. It returns a **zoomed-in, higher-res crop** of that feature.
4. Use the zoom to **correct the anatomy** on that part — get it scientifically right.
5. **Repeat for every feature** that needs fixing.

**Output of this stage:** a set of high-res, anatomically-corrected *crops* covering all the important parts of the dino.

---

## Stage 3 — Quilt the high-res master (Photoshop)

Now stitch the corrected high-res crops back into one complete, high-res dino.

1. Open Photoshop.
2. **Composite** the zoomed-in high-res fixed sections together.
3. **Quilt** them into a single high-res version of the full animal — all the corrected parts assembled into one image.
4. Use Photoshop's **generative features** to blend seams, fill gaps, and smooth the transitions between crops. (This is what makes compositing/stitching painless — lean on it.)

**Output of this stage:** one **high-res, anatomically-correct master image** of the dino.

---

## Stage 4 — Put it on a green screen

1. Take the new high-res master from Stage 3.
2. Ask Gemini (or Sora) to **place the dino on a green screen.**

**Output of this stage:** the high-res dino, isolated on green, ready to animate.

---

## Stage 5 — Animate in ComfyUI (the animation engine)

This is where the green-screen dino becomes a clean, **seamlessly looping** clip. The whole engine is built on one idea:

> **Image-to-video, first-frame → last-frame looping**, driven by a **five-beat JSON prompt template**. The last beat (`beat_return`) snaps the dino *pixel-for-pixel* back to the opening pose, so the clip loops forever with no visible cut.

### The workflow files (saved, ready to run on RunPod)

| File | Job |
|------|-----|
| `FFLF_Loop_Cycle_81fr.json` | The core image-to-video loop workflow. **F**irst-**F**rame **L**ast-**F**rame, **81 frames** per loop. This is the one you load the green-screen dino into. |
| `DinoUpscaler.json` | Upres / upscale the rendered loop. |
| `interpolator.json` | Frame interpolation (smooths motion / boosts frame rate). |
| `stegamation.aep` | After Effects tracking/comp template (per-dino; Stego is the reference build). |

> **Same pipeline for every dino.** The sheet only lists these files on the Stegosaurus row because **Stego is the template/reference build** — every other dino reuses the exact same workflow chain. They're not missing a step.
>
> **📦 The `.json` workflow files + RunPod config are shared separately by Tristan** (not committed in this repo yet) — he has all of them and will hand them over when ready. This doc is the method; those files make Stage 5 runnable.

**Run order:** green-screen dino → `FFLF_Loop_Cycle_81fr.json` → `DinoUpscaler.json` → `interpolator.json` → (optional) track/comp in After Effects.

> **Seed note:** on the current workflow, **a single seed is sufficient** — you don't need to seed-hunt.

### The five-beat JSON prompt template

Every animation is one JSON object shaped like this:

```jsonc
{
  "prompt": {
    "style": "photorealistic paleoart [species], anatomically accurate for its geologic period",
    "constraints": [
      "green screen background",
      "camera locked off, no camera movement",
      "torso/hips centered in frame as if the camera is tracking perfectly",
      "no net forward translation — walk-in-place treadmill illusion",
      "feet may slide subtly ONLY while planted, to simulate ground moving under the body"
    ],
    "beats": {
      "beat_1": "opening pose",
      "beat_2": "...",
      "beat_3": "...",
      "beat_4": "...",
      "beat_5": "...",
      "beat_return": "seamless, pixel-for-pixel return to beat_1 — same pose, foot placement, weight, head angle, tail/plate/spike orientation, lighting, silhouette"
    }
  }
}
```

**The non-negotiables in every prompt:**
- **Green screen + locked-off camera** — always, so it composites cleanly.
- **Treadmill / walk-in-place** — torso (or hips, for bipeds) stays centered "as if the camera is tracking." Planted feet slide *backward* to fake forward motion; **no net forward travel.** (Idle prompts instead say *all feet stay planted at all times.*)
- **Weight-driven physics language** — limb compression/extension, delayed tail inertia, overlapping/out-of-phase motion, visible breathing in the flanks.
- **`beat_return` must loop perfectly** — "pixel for pixel" back to beat 1.

### The animation set — build these per dino

For each dinosaur you produce up to **eight** beat-JSON prompts (one clip each):

| Animation | What it is |
|-----------|------------|
| **Walk (engineered)** | Primary walk-cycle loop — the treadmill walk-in-place. |
| **Walk (alt)** | Alternate walk variant. |
| **Idle (engineered)** | Idle loop #1 — breathing-driven (ribcage expansion, neck drift, tail counter-drift, blink). |
| **Idle (alt)** | Idle loop #2 — weight-shift / pendulum or head-scan idle. |
| **Walk → Idle** | Transition loop: walk decelerates, sliding fades to planted, breathing takes over. |
| **Idle → Walk** | Transition loop: intent → commitment → first step → treadmill slide ramps in. |
| **Reaction 1** | Defensive / alert / territorial posture toward an off-camera stimulus. |
| **Reaction 2** | Curiosity / investigation — head tilts, neck extension, blink. |

### Species-specific motion drivers (what makes each one read right)

- **Stegosaurus** — rigid dorsal plates + thagomizer tail; heavy quadruped.
- **T-Rex** — heavy skull, jaw parting, binocular alert lock; massive hindlimbs, vestigial arms.
- **Dandakosaurus** — quick, bird-like nervous head snaps; agile biped, long balancing tail.
- **Ankylosaurus** — tail-club pendulum + hunker-down defense; low armored "living tank."
- **Triceratops** — front-heavy; frill catches light; front/back rock; columnar limbs.
- **Sauropod** — enormous neck as the primary pendular counterbalance; long delayed-inertia tail chain.
- **Gigantspinosaurus** — massive paired shoulder spikes "seesaw"/display; low-slung heavy build.

**Output of this stage:** clean, seamlessly looping, upscaled animations per dino. 🦖

> The full per-dino prompt matrix lives in the source sheet — saved in this repo as **`dino animation engine - Sheet1.pdf`** (and the live Google Sheet "dino animation engine"). Copy the relevant beat-JSON from there as your starting prompt.

---

## Environments — same idea, simpler

Building backgrounds/environments works the same way, minus the anatomy obsession:

1. Generate environment pieces in **Gemini**.
2. **Quilt / stitch** them together in Photoshop.
3. Photoshop's **generative features** do the heavy lifting on compositing and seams — so stitching environments is easy.

---

## Quick reference — tools per stage

| Stage | Tool |
|-------|------|
| Base pose | Gemini (fallback: Sora), framed as paleontologist agent |
| Zoom / anatomy fixes | Gemini or Sora |
| Quilt high-res master | Photoshop (+ generative fill) |
| Green screen | Gemini or Sora |
| Animation (loop) | ComfyUI `FFLF_Loop_Cycle_81fr.json` on RunPod |
| Upscale | ComfyUI `DinoUpscaler.json` |
| Interpolation | ComfyUI `interpolator.json` |
| Track / comp | After Effects (`stegamation.aep` template) |

## Golden rules

- **Science first.** Reference before generation, always.
- **Low-res base is normal** — it's a starting point, not the deliverable.
- **Fix anatomy at zoom level**, then quilt up. Never try to fix a tiny detail on the full low-res image.
- **Let Photoshop's generative tools do the stitching.**
- **Every animation is a five-beat JSON loop** — and `beat_return` must come pixel-for-pixel back to beat 1.
- **Walk = treadmill.** Centered torso, planted feet slide back, no net forward travel.
- **Always green screen + locked-off camera** so it composites clean.
