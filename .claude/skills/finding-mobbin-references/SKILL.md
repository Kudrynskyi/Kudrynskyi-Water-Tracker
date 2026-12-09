---
name: finding-mobbin-references
description: Finds, reviews and saves real reference screens and flows from the Mobbin MCP for one Water Tracker screen, and records which patterns to borrow or avoid. Use before designing or wireframing any screen, or when the user asks for examples of how other apps solve a UI problem.
---

# Finding Mobbin references

For each screen:

1. Write a query that names one screen and the kind of app, for example "water tracker add drink sheet" or "health app reminder settings". Leave out style words like "modern" or "clean".
2. Call `Mobbin:search_screens` with `platform: ios`, `output_destination: design_tool` and `output_tool: Figma`. Use the same `task_intent` for every call in the task. For multi-step journeys such as onboarding, call `Mobbin:search_flows`.
3. Look at the returned images, not only the metadata. Pick 3 to 5 that are worth borrowing and 1 or 2 to avoid. Write one line each saying why.
4. Save the picks with `Mobbin:save_content` to the collection "Water Tracker: competitor references" (id `e48e2124-1866-4bda-b24e-6548fdf8285e`).
5. Record the pattern, the app and the `mobbin_url` in a sticky note next to the Figma frame and in the relevant doc.

Rules:
- Borrow patterns, never assets. No logos, characters, illustrations or copy from other apps.
- Cite with `mobbin_url`. Never commit Mobbin images to this public repo.
- Mobbin is iOS-heavy. For Android, check the Material 3 guidelines at m3.material.io.
- If Mobbin returns a usage or plan error, show it to the user word for word and stop.
