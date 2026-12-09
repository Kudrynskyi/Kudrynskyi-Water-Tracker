---
name: publishing-deck
description: Builds or updates the Water Tracker team presentation as a static HTML deck in deck/ and publishes it with GitHub Pages through a pull request. Use when the user asks to update, rebuild or publish the presentation.
disable-model-invocation: true
---

# Publishing the deck

The deck is `deck/index.html`: a single self-contained HTML file with a little CSS and JS and no build step. Images go in `deck/assets/` as PNGs exported from Figma at 2x. Arrow keys and space move between slides. The URL hash holds the slide number, and printing gives one slide per page.

Slide outline:
1. Title and the value proposition in one line
2. The problem
3. Who it's for (3 personas)
4. Competitor landscape (positioning map)
5. What users complain about
6. Our opening: 3 things we do better
7. How we work: 7 phases with gates, and Claude with the Figma MCP and Mobbin MCP
8. Flows and information architecture
9. Low-fi to high-fi
10. One slide per screen (9 slides), with iOS and Android side by side where both exist
11. Success metrics
12. Next steps

Steps:
1. Export frames with `Figma:get_screenshot` into `deck/assets/`. Never export Mobbin images.
2. Edit `deck/index.html`. One idea per slide and at most 25 words of body text.
3. Open the file locally, step through every slide, and fix any broken image or overflow.
4. Commit on a branch and open a PR. The workflow `.github/workflows/pages.yml` deploys `deck/` from `main`.
5. After the merge, load the GitHub Pages URL and check that the first and last slides render.
