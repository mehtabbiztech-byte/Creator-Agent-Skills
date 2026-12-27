---
name: produce-animated-scene-series
description: Generate an animated film, Short, or AI-presenter documentary scene by scene from a storyboard, workbook, or reference video, with locked character/voice consistency, seamless stitching, and a frame-by-frame QC pass. Use when the user brings a scene plan or reference to adapt into an original version.
---

# Produce an Animated Scene Series

## Lock the plan and the look first

- Extract the locked facts from the user's plan before generating
  anything: aspect ratio, scene duration, total runtime, character
  traits, wardrobe, palette, background, props that must never appear,
  and audio cues.
- Inspect every storyboard sheet against those locked facts. Boards
  drift — list the corrections you found (a face on a faceless
  character, a wrong background tone, a forbidden prop) and treat the
  locked facts as winning over the board.
- Save the locked brief, reference sheets, and storyboard images
  together in the project folder. A retry after a quota limit, or a new
  session, should regenerate from that pack without the user resending
  anything.
- Show each storyboard as its own image for approval before generation.
  A text summary of the boards is not the storyboard the user asked to
  approve.
- Treat a reference video as a format to learn from, not footage to
  copy. Extract its hook, beat order, pacing, and ending, then build
  original characters and action. Never re-dub or re-upload reference
  footage; never copy a reference script word by word or replicate its
  presenter's voice.

## Price the film before generating it

- Count presenter clips and B-roll clips separately. Multiply by the
  observed per-clip usage on each tool, and report what free/built-in
  routes can do beside what each paid account would spend, including
  shared credit pools and reset dates.
- Inventory generation quota per tool and per account before planning a
  batch. Read the actual balance in the tool, not a remembered plan
  figure. When quota expires soon, propose a spend plan mapping the
  balance to named videos in priority order — but never burn quota on
  filler with no approved concept.
- Confirm which video a short direction points at before spending a
  generation. "The starting clips" can mean the reference or the user's
  own film; guessing wrong burns quota on clips nobody asked for.

## Generate scene by scene

- Generate one scene at a time when the plan is modular. Do not promise
  a whole long film as one continuous generation.
- Carry continuity into each scene: use the previous clip and locked
  reference sheets where the tool supports it, name the exact end beat
  the scene must cut on, and restate locked traits and palette in every
  prompt instead of assuming the tool remembers them.
- Prompt state changes and forbidden wardrobe as explicit negatives in
  every scene. When a flaw still lands, trim or crop that segment out
  of the stitch where the story allows, disclose what remains, and
  carry the negative into the next generation.
- Never slow or stretch a clip to hit a requested duration. Stretched
  pacing is what gets a test rejected. Reach the length with another
  beat or a stitched scene, and deliver shorter with that stated
  plainly when the tool maximum is shorter.
- Keep one voice across every clip. Lock the chosen voice and a normal
  pace; calibrate pace in small steps — a slow voice corrected to fast
  overshoots. Fit voiceover to duration by shortening the script, not
  by speeding the voice.
- Deliver each finished scene as it lands and name the next scene you
  are starting. During a long render, show concrete progress (tool,
  piece count, scenes done) instead of silence.
- Report credits/usage spent and remaining with each external test.
  If a generation errors, verify whether quota was deducted before
  retrying once; stop and report when a second attempt fails.

## Verify and stitch

- Watch every finished scene and edit yourself before delivering or
  uploading — without waiting for the user to spot faults. Check
  duration, resolution, frame rate, audio presence and level, and look
  specifically for gaps, black or frozen frames, repeated/static
  stretches, slow pacing, and garbled joins. Fix and recheck.
- A contact sheet is a preview, never the quality check itself. Scan
  the whole final, inspect dense frames around every join, run a
  silence check on the audio, and confirm character identity and
  setting against the locked brief.
- Reconcile the duration arithmetic: piece durations, stitched file
  duration, and the duration you report must agree. Normalise mixed
  resolutions to one frame size before stitching.
- Keep burned-in labels and captions inside the safe frame after any
  zoom or crop. Check caption position and size on sample frames
  before a full render — one caption off-frame costs a whole rerender.
- Make joins seamless when the user wants one continuous piece:
  crossfade picture and audio together, normalise levels so music does
  not break, and check frames/audio around every join. For a looping
  Short, check the last beat flows back into the first.
- Check the file size before sending. Send a phone-downloadable share
  copy first (a ~15 MB file can fail on mobile data; ~6 MB usually
  works) and keep the full-quality master for upload.
- Report missing scenes by number. A draft missing its final scene is
  a draft, not the finished film.

## Handle limits honestly

- Report a region restriction as the result of that attempt, not a
  lasting fact about the account. If the user says their region
  changed, retest with a single scene.
- Label fallbacks honestly: animating storyboard stills with camera
  moves is a backup cut, not the generated scene; a prompt pack for an
  external editor is a handoff, not a rendered film.
- Prepare the blocked scene completely before waiting — storyboard,
  references, locked brief saved — so production resumes at full speed
  when generation opens again.
