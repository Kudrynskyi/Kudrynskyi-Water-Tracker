# Daily Drink (Water Tracker)

Design project for Daily Drink, a daily water intake tracker on iOS and Android. This repo holds the research, the rules for Claude, and the team deck. There is no app code yet.

## Figma
- File: Workshops 1-5 Month 2026, file key `UdvBAGlkXwrpdcnKcTpRGa`.
- Work only inside node `3519:23` (the Daily Drink area), in sections named `DD / Design system` and `DD / Screens`. Other frames on that page belong to other people. Don't move, edit or delete them.
- Frame names: `DD / <Platform> / <##> <Screen>`, for example `DD / iOS / 01 Today`.

## Review gates
The project owner approves each phase before the next one starts: plan, competitor analysis, UX research, design system, screens. Low-fi was dropped by the owner's decision. Don't start Figma work on a phase whose input hasn't been approved. Status lives in `docs/status.md`.

## Decisions already made
- iOS follows Apple HIG and Android follows Material 3. Each is designed natively, not ported.
- Scope: 5 dev-ready screens (Today, History, Reminders, Profile, Add drink sheet) on both iOS and Android, from one shared design system. 4-item tab bar: Today, History, Reminders, Profile.
- Accessibility target is WCAG 2.2 AA: 4.5:1 text contrast, 3:1 for UI parts, 44 pt and 48 dp targets.
- Tone is encouraging and never guilt-tripping. No weight-loss content. Sex is optional in goal setup.
- Reminders must react to recent intake, logs must be editable, and changing the goal never rewrites past days. These come from competitor review research.

## Public repo
- Don't commit Mobbin screenshots or competitor app assets. Link with `mobbin_url` instead.
- Don't commit secrets, tokens or personal data.

## How to check work
- Figma: after each change, call `get_screenshot` on the frame and fix clipping, overflow and contrast before moving on.
- Docs: every rating, price or quote has a source link.
- Deck: open `deck/index.html` locally and step through every slide before you open a PR.
