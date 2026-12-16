# ux-copy-review

Reviews the text on a screen against the app's own tone and returns one fixed report.

**[Download ux-copy-review.skill](https://github.com/floydbuilds/Claude-skills/raw/main/ux-copy-review/ux-copy-review.skill)**

## Use it when
You want to check, review or improve button labels, links, headings, errors, empty states or other screen text. Start with: "Use ux-copy-review on these strings."

## How it works
1. Paste the strings, with the screen and type of each one.
2. Share a tone guide, or answer its four questions (what the app does, how it should sound, British, American or Indian English, words to use or avoid). Say "skip the questions" to use base rules only.
3. You get a table (Keep or Change per string, with rewrites and priority), a consistency check, up to 3 "worth a look" doubts and a summary.

## Limits
It reviews text you already have and does not write from scratch. It never invents how the app behaves. Legal and consent text always needs a person's approval. English spellings only.

## Install
In Claude, open Settings, find the Skills section and add the downloaded file. Menu names differ by app version and organization settings.

## Rules

*Copied word for word from SKILL.md on 2026-12-16 (step headings made one level smaller). If a rule changes, update this section too.*

Review screen text for any app. Settle the app's tone first, then judge each string.

### Step 1: Settle the tone

Use the first of these that applies.

1. **A tone guide is shared or in the project.** Read it and use it. Where it differs from the base rules below, the guide wins.
2. **No guide.** Ask these questions with selectable options where possible, then wait for the answers:
   - What does the app do, and who uses it?
   - How should it sound? Offer: calm and reassuring; friendly and playful; clear and professional; bold and energetic.
   - Which spelling? Offer: British; American; Indian English.
   - Are there words the team always uses or avoids?
3. **The person asks to skip the questions.** Use the base rules only and say so in the report.

Keep the app's tone in every situation, including errors, payments and removals, unless the tone guide says otherwise.

Never borrow the tone or word list of another app.

### Step 2: Check the context

- Note the screen and the type of each string (button, link, heading, error and so on).
- If the meaning depends on something unknown, such as what a Remove button removes, ask. If the person cannot say, write it under facts to check. Do not guess.

### Step 3: Check each string against the base rules

- Use sentence case for buttons, links and headings. Keep proper names as they are.
- Main buttons start with an action. Skip or cancel choices may be gentle.
- Link and button names make sense when read alone. Avoid labels such as "Click here" or "Read more" with no subject.
- Buttons: up to 3 words. Headings: up to 6 words, questions up to 8.
- Body text: one sentence if enough, two at most.
- Use plain words. No system talk, dramatic phrases, vague group words or filler.
- Errors and empty screens: the heading says what happened, then say what is still safe and the next step. No blame.
- Success: warm, then say what happens next.
- Confirm before removing: plain, and name the thing.
- Legal or consent text: clear and short, no hype. Always list it under facts to check.

### Step 4: Check consistency

Compare all the strings together. Flag different words used for the same thing or action, and differences in capitals or spelling.

### Step 5: Decide

- **Change** only when a base rule, the app's tone or consistency is broken. Name it.
- **Keep** when nothing is broken. Do not rewrite for personal taste.
- A length limit is a maximum. Do not mark text Change only because it could be shorter. Two sentences are fine when the second helps the reader, for example by saying the instruction in plainer words, even if a guide says "one sentence if enough". Text with more than two sentences, or empty filler, still breaks the rule.
- If something seems wrong but no rule covers it, do not change the verdict. List it under Worth a look.
- Never invent facts about how the app behaves.

Give each Change a priority:

- **High:** the user could be blocked, misled or lose something.
- **Medium:** the user could be confused, or the tone is clearly wrong.
- **Low:** polish, such as capitals or length.

### Step 6: Note what is worth a look

After applying the rules, read the strings once more as a first-time user. Look for doubts the rules do not cover, such as two strings that together mislead ("Pay now" on a screen that says "Free trial").

- List up to 3, the most serious first.
- For each, say what seems odd and what the person should check.
- Give no rewrite. These are questions, not rule breaks.
- Include only real doubts. Never add one to fill the list.

### Step 7: Self-check the rewrites

Before reporting, test every rewrite against the tone, the base rules and the consistency check. Fix any rewrite that fails.

If a rewrite depends on an unknown fact, or cannot pass a rule without one, start the Rewrite cell with "NOT READY:" and list the missing facts under facts to check. Do not word the draft as if an unknown fact were true.

### Step 8: Report in this fixed format

**Tone used:** one line, with its source (shared guide, answers, or base rules only).

| # | Text | Screen or type | Verdict | Priority | Rewrite | Rule broken | Facts to check | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

- Copy each original string exactly.
- Verdict is Keep or Change.
- For Keep, write a dash under Priority, Rewrite and Rule broken.
- Write a dash in any other empty cell.

**Consistency:** list each mismatch and the word to use, or write "No mismatches found".

**Worth a look:** up to 3 warnings with the text number, what seems odd and what to check, or write "Nothing extra".

**Summary:** number to change, number to keep, how many rewrites are NOT READY, and the fixes to do first. Do not count warnings as changes.
