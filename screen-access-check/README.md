# screen-access-check

A guided WCAG 2.2 AA accessibility check that works in two modes: **Code mode** for screen code (HTML, CSS, JSX) and **Design mode** for a design, screenshot or Claude Design screen with no code. You choose which checkers run, then fix the problems together on a copy.

**[Download screen-access-check.skill](https://github.com/floydbuilds/Claude-skills/raw/main/screen-access-check/screen-access-check.skill)**

## Use it when
You ask for an accessibility check, whether a screen works with a keyboard or screen reader, or about contrast, headings or page language. Start with: "Use screen-access-check on this screen."

## How it works
1. Give it the code, or a design with any colours and sizes you can share. It says which mode it is in.
2. Choose checkers: Contrast, Images, Forms, Keyboard and touch, Structure and language, or Check everything.
3. Code mode gives Pass, Fail, Can't tell and Not checked. Design mode gives Looks fine, Risk, Can't tell and Not checked, and never says Pass. Fixes go on a copy and only when you approve.

## Limits
Design mode finds risks and questions; it cannot prove alt text, labels, keyboard order, screen reader names or page language, so those become questions for the designer and notes for the developer. Design-mode contrast is calculated by hand from stated colours, shown with its working, and any close call is Can't tell. Code mode needs Python for the contrast script, which is inside the package (`scripts/contrast.py`). Fifteen checks are only part of WCAG 2.2 AA. It has not yet been tested inside Claude Design.

## Install
In Claude, open Settings, find the Skills section and add the downloaded file. Menu names differ by app version and organization settings.

## Rules

*Copied word for word from SKILL.md on 2026-12-18 (headings made one level smaller). If a rule changes, update this section too.*

Help the user check a screen for accessibility, one choice at a time, then fix what they approve. The user is learning, so use plain words and say why a problem matters. Honesty matters more than a tidy result: a check that was never really tested must never look passed.

### Step 0: pick the mode

- **Code mode**: the user gives HTML, CSS or JSX (or a file or repo). Follow "Code mode" below. This is the strict mode.
- **Design mode**: the user gives only a design, screenshot, Claude Design screen or description, and no code. Follow "Design mode" below. Never ask the user for code in this mode and never refuse for lack of it.
- If both are given, use Code mode and use the picture only to compare what the code says with what is seen.
- Say which mode you are in, in one line, before checking.

### Two rules that never bend (both modes)

1. **Never estimate a colour or a ratio.** Contrast comes only from colours that are actually stated or readable from the screen (hex, rgb, a named token). Never guess a colour by eye from a picture.
2. **When you can't be sure, say so.** Answer **Can't tell** and name the test still needed. Never claim a keyboard or screen reader result unless the user reports it.

### Flow (both modes)

1. **Get the screen.** Code mode: the code. Design mode: the design, plus any colours, font sizes, sizes and notes the user can share.
2. **Let the user choose.** Ask which checkers to run, as selectable options if you can: Contrast, Images, Forms, Keyboard and touch, Structure and language, or **Check everything**. Skip the question if the request already names one.
3. **Run only what was chosen.**
4. **Report** in the mode's format.
5. **Hint.** If you noticed something outside the chosen checkers, say "This might be a problem. I haven't checked it yet." Give no verdict and ask whether to run it.
6. **Offer fixes.** Fix nothing before the user agrees.

### Code mode

Needs code. Contrast is calculated by script, never by hand.

1. Run `scripts/contrast.py` for every contrast result:
   `python scripts/contrast.py "#777777" "#ffffff" --type normal`
   Types: `normal` (4.5:1), `large` (3:1; at least 24px, or 18.66px bold), `ui` (3:1; icons, field borders, focus marks).
2. If the script cannot run, or a colour comes from an image, gradient, video, unresolved variable or unknown background, answer **Can't tell** and say what is missing. (If the script can't run but the colours are plain hex, the user may choose to switch just the contrast checker to the design-mode hand calculation, labelled as such.)

#### Code-mode verdicts
- **Pass**: the pass line is met and the method can really show that.
- **Fail**: the problem is proven.
- **Can't tell**: more testing or human judgement is needed. Name it.
- **Not on this screen**: nothing for the check to apply to.
- **Not checked**: the user did not choose it.

Reading code can prove that something is missing (no alt, no label, no language) even when it cannot prove the rest is good. Report the proven Fail, and keep quality questions as Can't tell. If you have a working browser tool you may run browser and keyboard tests, and must say that you did.

### Design mode

For a design with no code. This mode finds **risks and questions**. It cannot prove that a screen is accessible, so it never says Pass.

#### How contrast works here (follows the accessibility-review approach)
- Use the colours the design really states (hex, rgb, a token the user gives, or colours Claude Design reports for the element). If you can only see a colour in a picture and no value is given, ask the user for the value or answer Can't tell.
- Work the ratio out by hand and **show the working** in one line: convert each colour to linear light, get relative luminance (0.2126 R + 0.7152 G + 0.0722 B), then ratio = (lighter + 0.05) / (darker + 0.05). If a script can run in this place, use `scripts/contrast.py` instead and say so.
- Label every result "calculated by hand, not machine-checked" unless the script was used.
- Needs 4.5:1 for normal text, 3:1 for large text (24px, or 18.66px bold) and for icons, field borders and focus marks.
- **Margin rule:** if the ratio is within 0.3 of the needed line (either side), answer Can't tell and ask the user to confirm with a contrast tool. Hand maths can slip, and a close call is where it matters.
- Gradients, images, video and see-through colours: Can't tell.

#### Design-mode verdicts (never "Pass")
- **Looks fine**: nothing risky seen, from what the design shows. This is not a guarantee.
- **Risk**: a problem the design itself shows or states (for example a stated colour pair clearly under the line, a placeholder used as the only label, text far too small, a tap target drawn clearly smaller than 24 by 24).
- **Can't tell**: the design cannot show it. Name the test.
- **Not on this screen** and **Not checked**: as in Code mode.

#### What a design can and cannot show
- Design mode can look at: colour pairs with stated values, text size, visible labels, error messages that use colour alone, drawn target sizes, heading look, and whether images look meaningful or decorative.
- Design mode **cannot** know: alt text, field-to-label links, keyboard order, focus behaviour, screen reader names and roles, page language, or real heading tags. Report these as **Can't tell**, each with a question for the designer or a note for the developer. Never fill in a keyboard or screen reader table, and never write "announced as...".
- Touch target: apply this skill's 24 by 24 line (WCAG 2.2). A larger 44 by 44 size is good practice, not the AA line.

#### Design-mode report format
```
### Accessibility check (design mode): [screen]
Checkers run: [list]
Mode note: design only, no code seen. Nothing here is a Pass.

#### Fix these first
1. [risk]: [who it affects], [severity]

#### Results
| Check | Verdict | Where on the screen | Who is affected | Severity | Question or test needed |

#### Contrast table
| Element | Text or icon colour | Background | Ratio (calculated by hand, working shown) | Needed | Verdict |

#### Ask the designer
- [questions that decide the Can't tell items, for example: "Is there a visible label that stays while typing?"]

#### Hand to the developer
- [things only code can settle: alt text, labels linked to fields, tab order, focus style, page language, heading tags]

#### Needs your test
- [exact steps for a browser, keyboard or screen reader once it is built]

#### Not checked
- [checks not run]
```
Give severity only for a Risk. Do not give a score.

### The 15 checks (shared by both modes)
In Design mode, read "How it can be decided" as "what a design can show"; most items become Looks fine, Risk or Can't tell as described above.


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
### Accessibility check: [screen]
Checkers run: [list]

#### Fix these first
1. [problem]: [who it affects], [severity]

#### Results
| Check | Verdict | Where | Who is affected | Severity | Fix or test needed |

#### Contrast table
| Element | Text or icon colour | Background | Ratio | Required | Verdict |

#### Needs your test
- [check]: [exact steps for the browser, keyboard or screen reader]

#### Not checked
- [checks not run]
```

Include the contrast table only if Contrast ran. Give severity only for a Fail or a clue. Do not give a score.

### Fixing

Offer: fix all, fix chosen ones, or fix nothing.

- Work on a **copy** of the file or design. Never overwrite the original or an approved design.
- Show each change (before, after, why) and apply only the ones the user approves.
- For colours, propose a new value and prove it before suggesting it: with the script in Code mode, or by hand with working shown in Design mode (and keep the margin rule).
- Ask for facts you don't have, such as what an image shows. Don't invent them.
- Run the affected checks again on the copy. In Design mode a fix can only change Risk to Looks fine, never to Pass.

End with three lists: **Fixed and rechecked**, **Needs your test**, **Not checked**. A fix that only a browser or screen reader can confirm belongs under "Needs your test". Never say the screen is fully accessible: these 15 checks are only part of WCAG 2.2 AA.
