---
name: generate-dashboard-showcase-videos
description: Generate vertical dashboard/UI showcase Reels and Shorts in a locked series format — constant hook title, cycling dashboard screens, scrolling code strip, and a comment CTA. Use when showcasing an app, admin panel, or SaaS UI as short-form video.
---

# Generate Dashboard Showcase Videos

## The locked format

- 9:16 vertical, 1080×1920 master, 720×1280 delivery under 10 MB.
- 20–35 seconds at 30 fps. One dashboard per video, numbered as a
  series (Dashboard V1, V2, V3…) so viewers can binge the sequence.
- A constant hook title stays at the top for the whole video: the
  dashboard name plus one short promise. Start on the best screen in
  the first second; never a logo intro.
- The dashboard sits as a rounded window on a black or very dark
  background. Sidebar, top bar, and accent colour stay consistent
  across every screen — inconsistency reads as a different product.
- A scrolling code strip runs along the bottom (real, original code
  from the build, not copied from a reference creator).
- End screen: one comment CTA ("Comment CODE and I'll send the
  source") held long enough to read.

## Screen choreography

- Cycle 3–4 screens maximum: overview (metrics + charts) →
  list/categories → add/edit form → detail. Each screen earns its
  seconds with one animation: count-up numbers, growing bars, typing
  in a field, a toggle flipping.
- Animate one thing at a time. Simultaneous motion everywhere reads as
  noise at phone size.
- Keep text large enough to read on a phone without zooming. If a
  label needs squinting, cut it or enlarge it.
- Use original screens and code. A reference reel is a format to learn
  from, not assets to copy.

## Build and QC

- A coded renderer (HTML/canvas frames → ffmpeg) beats screen-recording
  for this format: exact timing, crisp text, repeatable series output.
- Watch the final at phone size: hook readable, screens legible, code
  strip moving but not distracting, CTA held, no static stretch
  longer than ~1 second without motion.
- Deliver master + share copy + cover frame, with caption, hashtags,
  and pinned comment drafted as separate copyable parts.

## Series discipline

- Same title position, same window geometry, same CTA every episode.
  The series look is the brand; novelty goes in the dashboard, not
  the frame.
- Track which episode numbers pulled comments; the CTA only works if
  you actually reply with the promised source.
