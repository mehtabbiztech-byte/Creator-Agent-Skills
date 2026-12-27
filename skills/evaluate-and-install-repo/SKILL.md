---
name: evaluate-and-install-repo
description: Evaluate a GitHub repo, tool, or skill pack before installing it — check whether the code matches the claim, what "free" really costs, and whether it beats what the user already has. Use when the user shares a repo/link and asks to install it or whether it is worth it.
---

# Evaluate and Install a Repo

## Judge the benefit before installing

- Read the repo itself before installing anything. Check what code
  actually exists, recent commits, tests, and docs. A thin prompt file
  with a one-line README and links to an outside site is not the
  generator its name claims.
- State the benefit in terms of the user's current work and tools:
  what it would replace or save, what it still needs (paid API key,
  GPU, stock footage, watermark), and whether a "free" claim means
  free generation or a free shell around paid services.
- Check overlap with what is already installed. If the user already
  has the workflow, say so and skip — duplicate installs are clutter,
  not capability.
- If there is no benefit, say so plainly and do not install. "Skip" is
  a complete answer; the user asked for judgment, not obedience.

## Safety check before running anything

- Inspect install scripts, dependencies, and network calls before
  executing. Prefer stdlib-only or well-known dependencies; flag
  postinstall scripts, credential requests, and telemetry.
- Never paste API keys or tokens into a third-party tool's config from
  chat. Keys go in the provider's own dashboard or a secure vault.
- Sandbox-check uploaded packs (zips of skills/prompts): Markdown-only
  is low risk; executables and scripts get read line by line or not
  run at all.

## Install the scoped part

- Install only the part that earns its place: CLI without the skill
  pack, one skill without the other thirty, the engine without the
  sponsor upsells in its README.
- Verify after install with a real test, not a version print: render
  the test clip, score the sample hook, run the example. Report what
  the test proved and what it did not.
- Record what was installed, from where, at what version/commit, and
  what it costs to run — so a later session can uninstall or update
  without archaeology.

## Report honestly

- Separate "installed and verified" from "installed, untested" from
  "looked at, skipped, here's why."
- Name the catch in the same message as the benefit: queue waits,
  watermarks, region locks, expiring credits, payout unavailability
  in the user's country.
