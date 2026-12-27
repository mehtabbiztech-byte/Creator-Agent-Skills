---
name: mechanics-explainer-videos
description: Short vertical mechanics-explainer videos — cross-section/cutaway view, slow-motion labels with leader lines, one mechanism per video, hook to payoff in 15-25 seconds. Use when making "how it actually works" Shorts/Reels about machines, tools, or everyday mechanisms.
---

# Mechanics Explainer Videos

## The locked format

- **9:16 vertical** (1080×1920 master, 720×1280 delivery), one
  mechanism per video, ~15–25 seconds.
- **Cross-section / cutaway view:** start on the whole object, move
  inside to the working part. The inside view is the product — if the
  mechanism is not visible, the video has no reason to exist.
- **Slow-motion labels:** plain part names with leader lines, short
  action phrases, large readable type. Every label fully inside the
  safe frame; a label clipped at the edge fails QC.
- **Hook in the first 2–3 seconds:** the paradox or result first
  ("This tiny tooth holds your whole load"), then the mechanism, then
  the payoff. No logo intro, no generic title slide.
- **Explanation voiceover plus burned-in captions synced to the
  voice.** Labels alone are not the format; viewers watch muted *and*
  listen, and retention data punishes voiceless explainers.

## Beat structure

1. **Hook (0–2s):** the surprising result or the stakes, object whole.
2. **Open it up:** shell slides/fades aside, camera pushes to the part.
3. **Mechanism in slow motion:** labelled parts move one at a time;
   each label lands as its part acts, not before.
4. **Reverse / failure beat:** show what stops it going backwards,
   breaking, or leaking — the "aha" is usually the lock, seal, or pawl.
5. **Payoff:** back to the whole object doing its job, loop-friendly
   final frame. Hold the payoff to the end; revealing it early is the
   most common retention leak.

## Production routes

- **AI generation:** storyboard first (one board per video, approved
  before generation), locked palette and label spelling restated in
  every prompt, characters/objects consistent across beats.
- **Coded animation:** deterministic frame rendering (e.g. PIL/Three.js
  scenes as a function of time) gives exact label placement and
  mechanical accuracy. Prefer it when label precision matters more
  than photorealism.
- Either way: mechanical accuracy over decoration. A beautiful video
  of a mechanism that does not work that way is a comment-section
  liability.

## QC before delivery

- Watch the whole final yourself: labels inside frame, spelling
  correct, captions synced, no gaps or static stretches, joins
  seamless, native pace (never stretched to hit a duration).
- Verify duration/resolution/audio with ffprobe; extract frames around
  every label change to check edges.
- Deliver a phone-downloadable share copy (aim <10 MB) plus the master.

## Topic selection

Pick mechanisms with a visible paradox and a moving lock/seal/lever:
zip ties, ratchet wrenches, door lock cylinders, bicycle freewheels,
staplers, ballpoint click mechanisms, flush valves, pressure cookers,
washing-machine drums. If you cannot name the one part that does the
magic, pick a different mechanism.
