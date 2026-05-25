# How to Make a Large Animated Dino — Workflow Guide

A step-by-step for building scientifically-grounded, photoreal animated dinosaurs (and environments) from scratch. Follow it top to bottom. Each stage feeds the next.

**The shape of it:** Research → Generate a posed dino → Zoom-fix the anatomy → Quilt a high-res master in Photoshop → Green-screen it → Animate in ComfyUI → Final animation.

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

## Stage 5 — Animate in ComfyUI

1. Load the green-screen dino into the **ComfyUI workflows** (the JSON workflows are all saved and ready).
2. Run them on the **configured RunPod** instance.
3. Out comes your **animation.**

**Output of this stage:** the finished animated dino. 🦖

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
| Animation | ComfyUI workflows on RunPod |

## Golden rules

- **Science first.** Reference before generation, always.
- **Low-res base is normal** — it's a starting point, not the deliverable.
- **Fix anatomy at zoom level**, then quilt up. Never try to fix a tiny detail on the full low-res image.
- **Let Photoshop's generative tools do the stitching.**
