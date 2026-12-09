# Daily Drink: brief and working plan

Live version with comments: [Working Plan & Brief](https://claude.ai/artifact/G2gMusP9t9WKsoCzySFDQL). This file is the repo copy.

## Product brief

Daily Drink is a mobile app that makes logging water take one tap and keeps people on track with a personal daily goal and well-timed reminders.

**Problem.** Most people don't know how much they drink in a day. Existing trackers either make logging slow (pick a cup, pick a size, confirm) or nag with fixed-interval reminders that people mute within a week.

**Audience**
- Busy office and remote workers who forget to drink while focused
- Fitness-minded people who want intake tied to workouts and weather
- People with a health reason to watch intake (pregnancy, kidney stones, doctor's advice)

**Platforms.** iOS (Apple HIG) and Android (Material 3), designed side by side so each feels native rather than a port.

**Product goals**
1. Log a drink in one tap from the home screen, a widget, the lock screen or the watch.
2. Set a personal daily goal from weight, activity and climate, editable at any time.
3. Send reminders that adapt to wake and sleep times and to what has already been logged.
4. Show progress over days and weeks so the habit is visible.

**In scope.** 5 dev-ready screens on iOS and Android (Today, History, Reminders, Profile, Add drink) from one shared design system, then a clickable prototype on GitHub.

**Out of scope for now.** Onboarding and goal setup, widgets and Live Activities, a watch app, social features, coaching content and paid plans.

**Proposed success metrics** (to agree with the team)

| Metric | Proposed target |
| --- | --- |
| Time to log a drink from the home screen | Under 2 seconds, 1 tap |
| Onboarding completion | 80% or more |
| Day-7 retention | 35% or more |
| Days per week the goal is met (active users) | 4 or more |
| Reminders turned off in the first week | Under 20% of users |

**Design principles.** Fast over feature-rich. Encouraging, never guilt-tripping. Native to each platform. Accessible: Dynamic Type and Android font scaling, VoiceOver and TalkBack labels, WCAG AA contrast.

## Working plan

| # | Phase | Output | Gate |
| --- | --- | --- | --- |
| 1 | Plan and Brief | This doc | Owner approves |
| 2 | Instructions and Skills | `CLAUDE.md`, `.claude/skills/`, `evals/` | |
| 3 | Competitor analysis, 10 apps | `docs/02-competitor-analysis.md`, Mobbin collection | Owner approves |
| 4 | UX research | `docs/03-ux-research.md`, flow diagrams | Owner approves |
| 5 | Design system in Figma | Section `DD / Design system` in node 3519:23 | Owner reviews |
| 6 | 5 dev-ready screens via Figma MCP and Mobbin MCP | Section `DD / Screens`, iOS and Android | Owner approves |
| 7 | Clickable prototype on GitHub (owner builds) | GitHub Pages | |

Low-fi was dropped at the owner's request to go straight to dev-ready UI. The trade-off is that layout problems surface later, so the prototype is where to catch them before development.

## The 5 screens

Four are the tabs of a 4-item tab bar. The fifth is the Add drink sheet, which opens from Today and History.

| # | Screen | Tab | Job | iOS pattern | Android pattern |
| --- | --- | --- | --- | --- | --- |
| 1 | Today | Tab 1 | Progress toward the goal, one-tap quick add, today's log | Large title, tab bar, quick-add buttons | Top app bar, navigation bar, FAB |
| 2 | History | Tab 2 | Week chart, days the goal was hit, average, streak, editable entries | Segmented control, inset list | Segmented buttons, M3 list |
| 3 | Reminders | Tab 3 | Smart reminders between wake and sleep, quiet after a drink, preview | Grouped list, toggles | M3 list, switches |
| 4 | Profile | Tab 4 | Daily goal, units, Apple Health or Health Connect, preferences | Inset grouped list | M3 list with sections |
| 5 | Add drink | Sheet | Presets, custom amount, drink type, time | Sheet with detents | M3 modal bottom sheet |

All screens meet WCAG 2.2 AA and are designed in light mode first. Dark mode comes after review.
