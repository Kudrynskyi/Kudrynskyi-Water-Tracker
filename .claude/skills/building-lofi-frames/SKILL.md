---
name: building-lofi-frames
description: Builds grayscale low-fidelity wireframes of the 9 Water Tracker screens in Figma through the Figma MCP, with real content, key states and a clickable main flow. Use only when the owner asks for wireframes. The current Daily Drink scope skips low-fi and goes straight to dev-ready screens.
---

# Building low-fi frames

Copy this checklist:

```
- [ ] 1. Load the figma-use skill, then Figma:create_session on file UdvBAGlkXwrpdcnKcTpRGa
- [ ] 2. Get references for each screen (finding-mobbin-references)
- [ ] 3. Create or reuse section "DD / Low-fi" inside node 3519:23
- [ ] 4. Build the 9 iOS frames, then the 3 Android frames
- [ ] 5. Add the required states
- [ ] 6. Wire the prototype
- [ ] 7. Screenshot check and fix
```

**Frame sizes.** iOS 402 x 874 (iPhone 17 Pro). Android 412 x 917.

**Low-fi style.** Grayscale only: white, 10% gray, 40% gray and black text. One typeface (Inter) in 3 sizes. Icons are labelled placeholder squares. Content is real: amounts like 250 ml and "1.4 of 2.5 L", real times, real labels. No lorem ipsum.

**Platform structure shows even in low-fi.** iOS uses a large title, a tab bar and sheets with detents. Android uses a top app bar, a navigation bar, a FAB and bottom sheets.

**Required states.** Today in an empty morning state and at mid-day. Add drink with presets and with the custom amount open. History showing a day with entries and swipe-to-delete with undo.

**Prototype.** Welcome, then Goal setup, Today, Add drink, and Today updated. Add a sticky note beside each frame with the screen's job and its Mobbin references.

**7. Check.** Call `Figma:get_screenshot` on the section. Fix overlaps, clipped text and inconsistent spacing, then take the screenshot again. Finish only when the screenshot is clean.
