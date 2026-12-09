---
name: designing-hifi-screens
description: Designs the final Daily Drink (Water Tracker) UI screens in Figma through the Figma MCP, using Mobbin references, design tokens as Figma variables, iOS HIG and Material 3 components, and light and dark modes. Use when building or changing any of the 5 screens (Today, History, Reminders, Profile, Add drink) or the shared design system.
---

# Designing high-fi screens

Platform rules and tokens are in [platform-rules.md](platform-rules.md). Read it before building.

Copy this checklist for each screen:

```
- [ ] 1. References (finding-mobbin-references)
- [ ] 2. Load figma-use, then Figma:create_session on file UdvBAGlkXwrpdcnKcTpRGa
- [ ] 3. Check libraries: Figma:search_design_system and Figma:get_libraries
- [ ] 4. Tokens exist as variables (light and dark modes)
- [ ] 5. Components exist for what the screen needs
- [ ] 6. Build the iOS frame in section "DD / Screens" inside node 3519:23
- [ ] 7. Build the Android frame from the same tokens and components
- [ ] 8. Dark mode by switching the variable mode (when the owner asks for it)
- [ ] 9. Screenshot check, then fix and repeat
```

**3. Libraries.** If the file has the Apple iOS UI kit or the Material 3 Design Kit enabled, use their components. Otherwise build local components and say so in the frame's note.

**4. Tokens.** Every colour, radius, spacing value and text style comes from a variable or style. No hard-coded hex on layers.

**5. Components.** Progress ring, quick-add button, drink row, stat card, list row, toggle row, widget tiles. Use auto layout everywhere.

**9. Check.** Call `Figma:get_screenshot` for each frame. Look for clipped text, contrast below WCAG AA, touch targets under 44 pt or 48 dp, and misaligned edges. Fix and take the screenshot again. Move to the next screen only when both screenshots are clean.
