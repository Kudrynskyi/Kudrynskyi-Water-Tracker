# Water Tracker

A daily water intake tracker for iOS and Android. Logging takes one tap, the goal is personal, and reminders react to what you have already drunk.

This repo is the project's working space. It holds the research, the rules and manuals that Claude follows when it works with the Figma MCP and the Mobbin MCP, and the deck we present to the team.

## What's here

| Path | What it is |
| --- | --- |
| `docs/01-brief-and-plan.md` | Product brief, the 7-phase working plan and the 9 screens |
| `docs/02-competitor-analysis.md` | 10 competitor apps: features, pricing, review pain points and UI patterns |
| `docs/status.md` | Which phase is approved and which is in progress |
| `docs/how-we-work-with-claude.md` | How the rules and skills are set up, and why |
| `CLAUDE.md` | Project rules that Claude loads in every session |
| `.claude/skills/` | Step-by-step procedures (Skills) for each repeatable phase |
| `evals/` | Test scenarios for checking that each skill works |
| `deck/` | Team presentation, published with GitHub Pages (coming in phase 7) |

## Workflow

1. Plan and Brief
2. Instructions and Skills
3. Competitor analysis
4. UX research
5. Low-fi frames in Figma
6. High-fi UI in Figma (Mobbin MCP references, Figma MCP build)
7. Presentation on GitHub Pages

Each phase has a review gate. See `docs/status.md`.

## Using the skills

Open this repo in Claude Code. Claude loads `CLAUDE.md` automatically and picks up the skills in `.claude/skills/` when a task matches their description. You can also call one directly, for example `/researching-ux`. `/publishing-deck` runs only when you call it, because it pushes to GitHub.

You need the Figma MCP and the Mobbin MCP connected in Claude.
