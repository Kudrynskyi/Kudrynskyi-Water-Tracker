# How we work with Claude

The setup follows Anthropic's published guidance for [Claude Code best practices](https://code.claude.com/docs/en/best-practices) and [Skill authoring](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices).

## Three layers

| Layer | What goes in it | Why |
| --- | --- | --- |
| `CLAUDE.md` | Only what Claude can't work out from the repo: the Figma file and page, review gates, decisions already made, the public-repo rules, and how to check work | Claude loads it into every session, so every line costs attention. Anthropic recommends keeping it short (under 200 lines). Ours is about 30. |
| Skills in `.claude/skills/` | One procedure per repeatable phase, with a checklist and a check step | Claude sees only the name and description until a task needs the skill, so long procedures don't weigh on unrelated work. |
| Hooks and settings | Rules that can't have exceptions | Not used yet. If a `CLAUDE.md` rule keeps being missed, it moves into a hook instead of getting more emphasis. |

## Rules we follow when writing skills

- Gerund names (`researching-competitors`), lowercase with hyphens, up to 64 characters.
- Descriptions in the third person that say what the skill does and when to use it. This is what Claude uses to pick a skill.
- Only write down what Claude doesn't already know. No explanations of what a persona or a wireframe is.
- A copyable checklist for multi-step work, and a feedback loop: screenshot, fix, screenshot again.
- MCP tools named in full, for example `Figma:get_screenshot` and `Mobbin:search_screens`.
- Reference files one level deep (for example `designing-hifi-screens/platform-rules.md`).
- Skills with side effects, like publishing the deck, set `disable-model-invocation: true` so they run only when someone calls them.
- No ALL-CAPS or IMPORTANT. Current models follow plain instructions, and heavy emphasis makes them over-apply rules.

## Evaluate, then iterate

Anthropic recommends writing evaluations before polishing skills, and refining them from real use. Each skill has 3 scenarios in `evals/`. After each phase:

1. Run the next task with the skill in a fresh Claude session.
2. Note where Claude went wrong or needed a correction.
3. Update the skill with only the missing piece, and add the failure as a new scenario.

These skills are v0. They were written before the design phases ran, so expect them to change after the first real low-fi and high-fi passes.
