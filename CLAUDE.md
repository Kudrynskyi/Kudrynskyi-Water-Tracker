# Water Tracker

Design project for a daily water intake tracker on iOS and Android. This repo holds the research, the rules for Claude, and the team deck. There is no app code yet.

## Figma
- File: Workshops 1-5 Month 2026, file key `UdvBAGlkXwrpdcnKcTpRGa`.
- Work only on page node `3518:22`, inside sections named `WT / Low-fi` and `WT / Hi-fi`. Other frames on that page belong to other people. Don't move, edit or delete them.
- Frame names: `WT / <Phase> / <Platform> / <##> <Screen> / <Mode>`, for example `WT / Hi-fi / iOS / 03 Today / Dark`.

## Review gates
The project owner approves each phase before the next one starts: plan, competitor analysis, UX research, low-fi frames, high-fi screens. Don't start Figma work on a phase whose input hasn't been approved. Status lives in `docs/status.md`.

## Decisions already made
- iOS follows Apple HIG and Android follows Material 3. Each is designed natively, not ported.
- Coverage: all 9 screens on iOS, plus Android versions of Today, Add drink and History.
- Tone is encouraging and never guilt-tripping. No weight-loss content. Sex is optional in goal setup.
- Reminders must react to recent intake, logs must be editable, and changing the goal never rewrites past days. These come from competitor review research.

## Public repo
- Don't commit Mobbin screenshots or competitor app assets. Link with `mobbin_url` instead.
- Don't commit secrets, tokens or personal data.

## How to check work
- Figma: after each change, call `get_screenshot` on the frame and fix clipping, overflow and contrast before moving on.
- Docs: every rating, price or quote has a source link.
- Deck: open `deck/index.html` locally and step through every slide before you open a PR.
