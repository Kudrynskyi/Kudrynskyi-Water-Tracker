# Daily Drink interactive demo

`demo/index.html` is a clickable web demo of the 5 Daily Drink screens (Today, History, Reminders, Profile, Add drink) on iOS and Android, built from the Figma frames in `DD / Screens`. It's a single HTML file with no build step.

Live (after the PR is merged and Pages is on): https://kudrynskyi.github.io/Kudrynskyi-Water-Tracker/demo/

- The switcher at the top shows iOS, Android, or both side by side. `#ios`, `#android` and `#both` in the URL open a view directly.
- Logging, editing and deleting drinks updates the ring, streak, week strip, History and Reminders on both platforms.
- Data is saved in the browser's localStorage only. "Reset demo" restores the seed data from the Figma frames.
- On a phone the demo fills the screen without a device frame.

## What's simplified
- Icons are placeholders for SF Symbols and Material Symbols, as in Figma.
- Light mode only. Dark tokens exist in Figma, but no dark frames yet.
- Past days hold daily totals only, so they're read-only here.
- iOS pickers open as sheets. A production iOS app would push a detail list for settings like Repeat or Sound.

## How to check a change
Open `demo/index.html` in a browser, then in both platforms: add a drink from Quick add and from the sheet, edit and delete one, cross the goal, change the goal and units in Profile, and switch reminders off.
