# Platform rules and tokens

## iOS (Apple HIG) and Android (Material 3)

| | iOS | Android |
| --- | --- | --- |
| Navigation | Tab bar, large titles | Navigation bar, top app bar |
| Primary add | Prominent button in the thumb zone | FAB or filled button |
| Sheets | Sheet with medium and large detents | Modal bottom sheet with drag handle |
| Lists | Inset grouped lists | M3 lists with dividers or cards |
| Switch | Native UISwitch, system green (owner's decision; WCAG 1.4.11 exempts unmodified system controls) | Native M3 Switch |
| Segmented | Segmented control | Segmented buttons |
| Icons | SF Symbols | Material Symbols Rounded |
| Type | Inter (same family on both, owner's decision), HIG sizes (Large Title 34, Title 2 22, Body 17, Footnote 13), Dynamic Type via UIFontMetrics | Inter, M3 type scale (Display S 36, Title L 22, Body L 16, Label M 12), scales with system font size |
| Minimum touch target | 44 x 44 pt | 48 x 48 dp |
| Widgets | WidgetKit small and medium, lock screen, Live Activity | Glance widget, notification actions |

## Accessibility
- Text contrast WCAG AA: 4.5:1 for body text, 3:1 for large text and UI components.
- Layouts survive Dynamic Type up to AX sizes and Android font scale 200%.
- Every icon-only control has a label for VoiceOver and TalkBack.
- Never use colour alone to show the goal state. Pair it with a number or icon.

## Starter tokens (to be refined in the Hi-fi phase)

| Token | Light | Dark |
| --- | --- | --- |
| color/primary | #0A84FF | #409CFF |
| color/water | #2AA7DF | #4CC3F2 |
| color/surface | #FFFFFF | #1C1C1E |
| color/background | #F2F4F7 | #000000 |
| color/text/primary | #0B1220 | #F5F7FA |
| color/text/secondary | #5B6472 | #A0A8B5 |
| color/success | #1F9D55 | #34C76F |

Spacing: 4, 8, 12, 16, 24, 32. Radius: 8, 12, 16, 28 for sheets.
