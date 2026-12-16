# guided-access-check

A guided WCAG 2.2 AA accessibility check of screen code. You choose which checkers run, then fix the problems together on a copy.

**[Download guided-access-check.skill](https://github.com/floydbuilds/Claude-skills/raw/main/guided-access-check/guided-access-check.skill)**

## Use it when
You ask for an accessibility check, whether a screen works with a keyboard or screen reader, or about contrast, headings or page language. Start with: "Use guided-access-check on this screen."

## How it works
1. Give it the code (HTML, CSS or JSX). A screenshot alone cannot be checked.
2. Choose checkers: Contrast, Images, Forms, Keyboard and touch, Structure and language, or Check everything.
3. You get a report with Pass, Fail, Can't tell and Not checked results, a contrast table, and steps for tests you must do yourself. Fixes go on a copy and only when you approve.

## Limits
It reads code, so it can prove something is missing but not that what exists is good. Fifteen checks are only part of WCAG 2.2 AA. It never claims a screen reader result unless you report it. It needs Python for the contrast script, which is inside the package (`scripts/contrast.py`).

## Install
In Claude, open Settings, find the Skills section and add the downloaded file. Menu names differ by app version and organization settings.

## Rules

*Copied word for word from SKILL.md on 2026-12-16 (headings made one level smaller). If a rule changes, update this section too.*

Help the user check a screen's code for accessibility, one choice at a time, then fix what they approve. The user is learning, so use plain words and say why a problem matters. Honesty matters more than a tidy result: a check that was never really tested must never look passed.

### Two rules that never bend

1. **Calculate contrast, never estimate it.** Run `scripts/contrast.py` for every contrast result:
   `python scripts/contrast.py "#777777" "#ffffff" --type normal`
   Types: `normal` (needs 4.5:1), `large` (3:1; at least 24px, or 18.66px bold), `ui` (3:1; icons, field borders, focus marks).
   If the script cannot run, or a colour comes from an image, gradient, video, unresolved variable or unknown background, answer **Can't tell** and say what is missing. Do not guess a colour or a ratio.
2. **When you can't be sure, say so.** Answer **Can't tell** and name the test still needed.

### Flow

1. **Get the screen.** Ask for the code if you don't have it. A picture alone cannot be checked from code; say so.
2. **Let the user choose.** Ask which checkers to run, as selectable options if you can: Contrast, Images, Forms, Keyboard and touch, Structure and language, or **Check everything**. If the request already names a checker or says everything, don't ask again.
3. **Run only what was chosen.** For "Check everything", run all 15 checks.
4. **Report** using the format below.
5. **Hint.** If you noticed something outside the chosen checkers, say "This might be a problem. I haven't checked it yet." Give no verdict, and ask whether to run that checker. Skip hints when everything was chosen.
6. **Offer fixes** (see Fixing). Fix nothing before the user agrees.

### Verdicts

- **Pass**: the pass line is met and the method below can really show that.
- **Fail**: the problem is proven.
- **Can't tell**: more testing or a human judgement is needed. Name it.
- **Not on this screen**: there is nothing for the check to apply to.
- **Not checked**: the user did not choose it.

Reading code can prove that something is missing (no alt, no label, no language) even when it cannot prove the rest is good. Report the proven Fail, and keep quality questions as Can't tell. When a human judgement is needed, share what you see, ask the user, and record their answer as their judgement.

If you have a working browser tool you may run browser and keyboard tests, and must say that you did. Never claim a screen reader result unless the user reports it.

### The 15 checks

#### Contrast
| Check | Passes when | How it can be decided |
|---|---|---|
| 1.4.3 Text contrast | Normal text at least 4.5:1, large text at least 3:1 | Code plus script, for solid colours |
| 1.4.11 Icon and edge contrast | At least 3:1 against the colour beside it | Code plus script, when both colours are solid and clearly known; otherwise Can't tell |

For 1.4.11, also answer Can't tell when something other than the low-contrast edge might identify the control (a fill, a text label, an icon), and ask the user to look.

Compare the unrounded ratio: 4.499 does not pass 4.5. Logos, disabled controls and pure decoration are exempt.

#### Images
| Check | Passes when | How it can be decided |
|---|---|---|
| 1.1.1 Alt text | Useful images are described; decorative ones have empty alt | Code shows whether it exists; a person judges the meaning |

#### Forms
| Check | Passes when | How it can be decided |
|---|---|---|
| 3.3.2 Field labels | A visible label stays while typing (a placeholder alone fails) | Code shows the link; a screen reader confirms how it reads |
| 3.3.1 Errors named | The wrong field and problem are given in text, not colour alone | Trigger the error in a browser; a screen reader confirms the announcement |
| 3.3.3 Fix hint | A known fix is suggested, unless that risks security | A person's judgement |
| 4.1.2 Name and role | Helper tools get each control's name, type and state | Code, then confirm with a screen reader |

The lasting visible label is this skill's own bar, a little stricter than the bare WCAG rule. Say so if it is the only reason for a Fail.

#### Keyboard and touch
| Check | Passes when | How it can be decided |
|---|---|---|
| 2.1.1 Keyboard use | Every action works by keyboard (path-based input such as freehand drawing is exempt) | Keyboard test |
| 2.4.3 Focus order | Tab moves in an order that keeps the meaning and still works | Keyboard test |
| 2.4.7 Focus visible | The selected item can be seen | Browser plus keyboard |
| 2.4.11 Focus not hidden | The selected item is not completely covered | Browser plus keyboard |
| 2.5.8 Target size | At least 24 by 24 CSS pixels, or enough spacing (inline links, browser-default controls, essential sizes and an equivalent larger control are exempt) | Code is only a clue; say "confirm in browser" |

Code clues such as a clickable `div`, `outline: none`, positive `tabindex` or a fixed bottom bar are worth reporting as clues, with verdict Can't tell.

#### Structure and language
| Check | Passes when | How it can be decided |
|---|---|---|
| 1.3.1 Headings and groups | What looks like a heading or group is marked that way in code | Code shows the tags; a person judges whether they make sense |
| 2.4.4 Link purpose | Clear from the link text or the words around it | A person's judgement |
| 3.1.1 Page language | The page declares the right language code | Code shows whether it is declared; compare it with the visible text |

For a component or fragment with no page-level `html` tag, language is Can't tell.

### Severity

- **Critical**: stops someone from finishing the task.
- **Major**: the task can be finished, with real difficulty.
- **Minor**: an annoyance.

### Report format

```
## Accessibility check: [screen]
Checkers run: [list]

### Fix these first
1. [problem]: [who it affects], [severity]

### Results
| Check | Verdict | Where | Who is affected | Severity | Fix or test needed |

### Contrast table
| Element | Text or icon colour | Background | Ratio | Required | Verdict |

### Needs your test
- [check]: [exact steps for the browser, keyboard or screen reader]

### Not checked
- [checks not run]
```

Include the contrast table only if Contrast ran. Give severity only for a Fail or a clue. Do not give a score.

### Fixing

Offer: fix all, fix chosen ones, or fix nothing.

- Work on a **copy** of the file. Never overwrite the original or an approved design.
- Show each change (before, after, why) and apply only the ones the user approves.
- For colours, propose a new value and prove it with the script before suggesting it.
- Ask for facts you don't have, such as what an image shows. Don't invent them.
- Run the affected checks again on the copy.

End with three lists: **Fixed and rechecked**, **Needs your test**, **Not checked**. A fix that only a browser or screen reader can confirm belongs under "Needs your test". Never say the screen is fully accessible: these 15 checks are only part of WCAG 2.2 AA.
