# Prompt Templates — Stages 1–4

Reusable, copy-paste prompts for the image stages (before ComfyUI). Fill the `[BRACKETS]`. These cover the gap the workflow doc points at ("frame it as a paleontologist agent") with actual wording. For the animation stage (Stage 5), use the verbatim five-beat JSON in [`DINO-PROMPTS-APPENDIX.md`](./DINO-PROMPTS-APPENDIX.md).

> Tools: **Gemini** primary, **Sora** fallback, for all four templates below.

---

## 1 · Base pose — the paleontologist agent (Stage 1)

Frame the model as a scientist reconstructing a real animal, **not** an artist making something cool. Attach your reference images (bones, paleo art, skeletals).

```
You are a paleontologist and paleo-reconstruction artist. Using the attached
reference (skeletal diagrams, fossil evidence, and paleo art), reconstruct a
PHOTOREALISTIC, anatomically accurate [SPECIES] as it would have looked alive
in the [GEOLOGIC PERIOD].

Requirements:
- Anatomy must be faithful to current fossil evidence: correct proportions,
  posture, limb articulation, skull shape, [skin / scute / feather / armor]
  coverage, and scale.
- Full body, [side / three-quarter] view, standing in a neutral natural pose.
- Photoreal — real skin texture, real lighting, like a wildlife photograph.
- Neutral, even lighting. Plain/simple background.
- No stylization, no cartoon, no fantasy embellishment.

Prioritize scientific accuracy over drama.
```

**Expect a lower-res result — that's fine.** It's your base, not the deliverable.

---

## 2 · Zoom + anatomy fix (Stage 2)

Run once per feature you need to correct (head, hands/claws, hips, feet, tail, skin). Use the base image as the source.

```
Using the attached image as the source, zoom in tightly on the [FEATURE]
(e.g. the skull / forelimb / hip-to-tail junction / hind foot).

Render that region at HIGH RESOLUTION and CORRECT the anatomy to match the
fossil evidence: [specific fix — e.g. "pronated wrists should face inward,
not down" / "five-toed plantigrade foot" / "tail held horizontal off the
ground"]. Keep lighting, skin texture, and color consistent with the source
so it composites seamlessly.
```

Collect one clean high-res crop per feature. These get quilted in Photoshop (Stage 3).

---

## 3 · (Photoshop, Stage 3 — not a model prompt)

Composite the high-res fixed crops into one full-body master. Use **generative fill** to blend seams and fill gaps. No AI prompt needed beyond Photoshop's own generative tool — keep edits local to the seams.

---

## 4 · Green screen (Stage 4)

Take the finished high-res master.

```
Using the attached image, place this [SPECIES] on a solid, evenly-lit
CHROMA-KEY GREEN SCREEN background. Keep the animal exactly as-is — same pose,
proportions, anatomy, texture, lighting, and color. Do not alter the dinosaur.
Clean edges, no green spill on the subject. Locked-off framing, full body in frame.
```

Output feeds straight into the ComfyUI loop workflow (Stage 5).

---

## 5 · Animation (Stage 5) — use the appendix

Don't write these freehand. Copy the verbatim five-beat JSON for your `[SPECIES] + [ANIMATION]` from [`DINO-PROMPTS-APPENDIX.md`](./DINO-PROMPTS-APPENDIX.md), then adapt. Every one already encodes the non-negotiables:

- green screen + locked-off camera
- treadmill walk-in-place (centered torso, planted feet slide back, no net travel) — or all-feet-planted for idles
- weight-driven physics
- `beat_return` loops pixel-for-pixel back to `beat_1`

---

## Environments (same muscle, simpler)

```
Generate a photorealistic [ENVIRONMENT — e.g. Late Cretaceous floodplain,
volcanic basin, fern prairie] in pieces: [foreground], [midground], [sky/back].
Consistent lighting, time of day, and lens across all pieces so they tile.
```

Then **quilt the pieces in Photoshop** with generative fill — same compositing approach as the dino, minus the anatomy obsession.
