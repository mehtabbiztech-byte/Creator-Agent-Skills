# Contributing

Thanks for helping make these skills sharper. The bar is simple: **every
rule should come from a real failure or a real win in production.**

## What makes a good contribution

- **A new skill** for a creator workflow not covered yet (podcasts,
  livestreams, thumbnail testing, sponsorship outreach…). One folder,
  one `SKILL.md`, valid frontmatter (`name` + `description`).
- **A sharper rule** in an existing skill: name the failure it prevents.
  "Check captions on sample frames before the full render — one caption
  off-frame costs a whole rerender" beats "be careful with captions."
- **A worked example** in `examples/`: the brief, the plan the agent
  made, what it checked, and the result. Real numbers welcome; remove
  anything private (handles, emails, account IDs) first.
- **A failure-mode report** as an issue: what the agent did wrong, what
  rule would have prevented it.

## Skill format

```markdown
---
name: your-skill-name
description: One or two sentences. Say what it does and when to use it —
  this is what agents match tasks against.
---

# Title

## Section
- Imperative, specific rules. Prefer "do X, verify Y" over advice.
```

- Keep skills self-contained; link to other skills in this repo by
  relative path instead of duplicating rules.
- No personal data, no account names, no API keys, no copied text from
  third-party skill packs. Original writing only — if a rule came from
  someone else's published skill, credit and link instead of copying.
- Platform rules change: date any claim about quotas, limits, or UI
  behaviour ("as of Dec 2026…") so readers know when to re-check.

## Pull requests

1. Fork, branch, make the change.
2. If you touched a skill, add or update its example so reviewers can see
   the behaviour change.
3. Describe the production situation behind the change in the PR body.

Small PRs merge fastest. Issues labelled `good first issue` are scoped
for a first contribution.
