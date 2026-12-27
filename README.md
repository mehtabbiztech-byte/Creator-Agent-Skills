# Creator Agent Skills

**Agent skills for people who actually publish.** Battle-tested `SKILL.md`
workflows for making videos, running channels, and shipping creative work
with an AI agent — not prompt collections, but the operating rules that
survive contact with real uploads, real quotas, and real audiences.

Most skill repos teach an agent to write code. These teach it to run a
creator pipeline: storyboard → generate scene by scene → quality-check the
whole final → publish → verify it actually landed → read the numbers and
fix what flopped.

## Why these exist

Every skill here was distilled from production work: animated short films
built clip by clip, explainer Shorts with burned-in labels, channels
audited and relaunched, posts rescued from wrong-account and
stalled-distribution traps. The rules are specific because the failures
were specific — a caption clipped at the frame edge, a "scheduled" post
that never existed, a stretched clip that killed pacing, a dashboard
video nobody could read on a phone.

## The skills

| Skill | What it does |
|---|---|
| [produce-animated-scene-series](skills/produce-animated-scene-series/SKILL.md) | Generate an animated film/Short scene by scene from a storyboard or workbook, with locked character/voice consistency, seamless stitching, and a frame-by-frame QC pass before delivery. |
| [manage-youtube-channel](skills/manage-youtube-channel/SKILL.md) | Audit, set up, and run a YouTube channel: verify the exact channel/account, fix packaging, prune/relaunch underperformers, run the publishing queue, and monitor numbers without guessing. |
| [mechanics-explainer-videos](skills/mechanics-explainer-videos/SKILL.md) | Vertical cutaway explainer Shorts — one mechanism per video, slow-motion labels with leader lines, hook → mechanism → payoff in 15–25 seconds. |
| [generate-dashboard-showcase-videos](skills/generate-dashboard-showcase-videos/SKILL.md) | 9:16 UI/dashboard showcase Reels in a locked series format: constant hook title, cycling screens, code strip, comment CTA. |
| [social-post-targeting](skills/social-post-targeting/SKILL.md) | Edit, reschedule, replace, or cross-post the *right* social post: resolve "the video I just uploaded" from the live list, verify each platform separately, never claim live from a queued command. |
| [build-game-prototype](skills/build-game-prototype/SKILL.md) | Build a playable game prototype to an approval gate, QA it like a player on a phone viewport, then publish/enter/monitor on a jam or platform. |
| [evaluate-and-install-repo](skills/evaluate-and-install-repo/SKILL.md) | Judge a GitHub repo before installing it: does the code match the claim, what does "free" really cost, and is it worth it for your current work? |

Worked examples for each skill live in [examples/](examples/).

## Install

These are plain `SKILL.md` files — no build step, no dependencies.

**Claude Code**

```bash
git clone https://github.com/mehtabbiztech-byte/creator-agent-skills.git
cp -r creator-agent-skills/skills/* ~/.claude/skills/
```

**Codex / Cursor / other SKILL.md agents**

```bash
git clone https://github.com/mehtabbiztech-byte/creator-agent-skills.git
# copy the skills you want into your agent's skills directory, e.g.
cp -r creator-agent-skills/skills/produce-animated-scene-series <your-skills-dir>/
```

Or install a single skill by copying just its folder — each skill is
self-contained. Restart your agent and it will pick the skill up from the
frontmatter description when a matching task comes in.

## How to use

Just describe the job. Examples:

- "Here's my storyboard — generate this animated Short scene by scene."
- "My last three Shorts flopped. Audit the channel and tell me why."
- "Make a 20-second cutaway video of how a ratchet wrench works."
- "Replace the stalled Reel from yesterday with the new cut."
- "Should I install this repo? It claims free unlimited video generation."

The skill triggers on the task shape and walks the agent through the
checks a human producer would do.

## Contributing

New skills, sharper rules, and worked examples are welcome — especially
from creators running real channels. See [CONTRIBUTING.md](CONTRIBUTING.md).
Good first contributions: add an example, tighten a QC checklist, or
document a failure mode you hit in production and the rule that prevents it.

## License

[MIT](LICENSE)
