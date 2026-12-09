# Brief and working plan

Live version with comments: [Working Plan & Brief](https://claude.ai/artifact/G2gMusP9t9WKsoCzySFDQL). This file is the repo copy.

## Product brief

A mobile app that makes logging water take one tap and keeps people on track with a personal daily goal and well-timed reminders.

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

**In scope.** Onboarding, goal setup, today view, logging, history and stats, reminders, streaks, settings with Apple Health and Health Connect sync, and widgets.

**Out of scope for now.** Social features, coaching content, paid plans and a watch app design.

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
| 5 | Low-fi frames in Figma | Section `WT / Low-fi`, clickable main flow | Owner approves |
| 6 | High-fi UI via Figma MCP and Mobbin MCP | Section `WT / Hi-fi`, light and dark | Owner approves |
| 7 | Presentation on GitHub | `deck/` on GitHub Pages | |

## The 9 screens

| # | Screen | Job | iOS pattern | Android pattern |
| --- | --- | --- | --- | --- |
| 1 | Welcome | Explain the value in one line, start setup | Full-screen onboarding, Sign in with Apple | Full-screen onboarding, Google sign-in |
| 2 | Goal setup | Weight, activity, climate, wake and sleep times, then a suggested goal | Stepped form, wheel pickers | Stepped form, M3 sliders and time pickers |
| 3 | Today | Progress toward the goal, one-tap quick add, today's log | Large title, tab bar | Top app bar, navigation bar, FAB |
| 4 | Add drink | Custom amount, drink type, time | Sheet with detents | M3 bottom sheet |
| 5 | History and stats | Week and month charts, averages, best days | Segmented control | Segmented buttons |
| 6 | Reminders | Smart schedule between wake and sleep, quiet hours | Grouped list, toggles | M3 list, switches |
| 7 | Streaks and achievements | Current streak, milestones | Cards, SF Symbols | Cards, Material Symbols |
| 8 | Settings and health sync | Units, goal, Apple Health or Health Connect, theme | Inset grouped list | M3 list with sections |
| 9 | Widgets and notification | Home and lock screen widgets with quick add, actionable reminder | WidgetKit, Live Activity | Glance widget, notification actions |

Every screen ships in light and dark mode. Coverage: all 9 on iOS, plus Android versions of screens 3, 4 and 5.
