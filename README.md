# Claude skills

Three skills for design review work. Download the `.skill` file you need and add it in Claude's Skills settings. Menu names differ by app version and organization settings.

| Skill | Use it for | File |
| --- | --- | --- |
| ux-copy-review | Reviewing screen text (buttons, links, headings, errors, empty states) against an app's tone | `ux-copy-review.skill` |
| guided-access-check | A guided WCAG 2.2 AA accessibility check of screen code (HTML, CSS, JSX) | `guided-access-check.skill` |
| quote-backed-themes | Grouping raw feedback into themes backed by exact, checked quotes | `quote-backed-themes.skill` |

## Install

1. Download the file. On GitHub, open it and choose the download button.
2. In Claude, open Settings and look for the Skills section. Add the `.skill` file there.
3. Start your first message with the skill name, for example: "Use ux-copy-review on these strings."

guided-access-check includes a helper script (`scripts/contrast.py`) inside its package, so install the whole `.skill` file and not just its text.
