# UX research

The full version with flow and IA diagrams is the [UX Research doc](https://claude.ai/artifact/GGUPaUZi6Az5Qnv4zSgqsL). This is the summary for the repo.

This is desk research based on the competitor analysis and store reviews. No users have been interviewed yet. Claims are tagged as evidence (linked) or assumption (to validate).

## Personas
- **Olena, the focused worker.** Mutes reminders that fire right after she drinks. Logs from a widget. Stays if reminders go quiet when she is on track.
- **Marco, the active one.** Watch and phone disagree for him. Wants the goal to rise with workouts and heat.
- **Sara, the health-guided.** Has a doctor's fixed target. Needs an editable history and a manual goal.

## Top jobs
1. Log a drink without opening the app (6 to 10 times a day)
2. See how far I am from today's goal
3. Get a nudge only if I'm behind
4. Fix a wrong entry or add a missed drink
5. Have the goal rise on hot or active days
6. See weekly progress

## Information architecture
4 tabs on both platforms, in the same order: **Today, History, Reminders, Profile**. **Add drink** is a modal sheet opened from Today (the + button or FAB) and from History ("Add earlier drink").

## Usability principles
1. A drink is logged in 1 tap from Today.
2. Any entry from the last 7 days can be edited or deleted in 2 taps, and every delete can be undone.
3. No reminder fires within the quiet window after a log.
4. The goal and today's total can be read in under 2 seconds.
5. No copy blames the person.
6. Every screen works at the largest text size without truncating the amount.

## Goal baseline
[EFSA](https://www.efsa.europa.eu/en/press/news/nda100326) considers 2.0 L of total water a day adequate for women and 2.5 L for men, and that includes water from food. The default goal when sex isn't given is 2.0 L, and it can always be changed by hand.

## Test plan
5 moderated participants on the clickable prototype, with at least 2 on Android. Tasks: log a drink, add a missed coffee at 10:00, fix a wrong 500 ml entry, quiet reminders after drinking, read this week's result.
