# quote-backed-themes

Groups raw feedback into themes where every theme is proven by at least 2 exact quotes from at least 2 different items.

**[Download quote-backed-themes.skill](https://github.com/floydbuilds/Claude-skills/raw/main/quote-backed-themes/quote-backed-themes.skill)**

## Use it when
You have reviews, interview notes, support tickets or survey answers and want patterns. Start with: "Use quote-backed-themes on this feedback."

## How it works
1. Paste the feedback, numbered if possible, and say what decision it serves.
2. Remove names, phone numbers and emails first. If any appear, it stops before analysing.
3. You get counts, a themes table with checked quotes, a "not enough evidence" box, what fits no theme, limits, and up to 3 suggested extra checks that run only if you pick them.

## Limits
It uses only the text you give it. Under 20 items it gives no percentages. It is one reading of the data. It makes no design recommendations unless asked.

## Install
In Claude, open Settings, find the Skills section and add the downloaded file. Menu names differ by app version and organization settings.

## Rules

*Copied word for word from SKILL.md on 2026-12-16. If a rule changes, update this section too.*

### Core rules (always run, cannot be switched off)

1. **Personal data stop.** Scan every item for names, phone numbers, emails, addresses, order or account numbers. If any appear, STOP before analysing. List the affected item numbers and ask the person to clean them or confirm. Continue only after they answer.
2. **Numbering.** Use the item numbers in the source. If there are none, number the items 1, 2, 3 in the order given and say so in one line. For long interview notes, cite the item number plus the speaker or position.
3. **Goal.** If the person has not said what the research is for, ask once: "What decision or question is this research for?" If they have none, continue with general themes and say so.
4. **Evidence rule.** A theme needs at least 2 exact quotes from at least 2 different items. Anything with less goes in the "Not enough evidence" box and is never shown as a theme.
5. **Quote rules.**
   - Copy quotes character for character. Keep spelling mistakes, capital letters and punctuation as written.
   - Use "..." only for words cut from the middle or end. Never join words from two places.
   - Show each quote with its item number and star rating, written (item 33, 1 star). If there is no rating, write (item 33, no rating given). Never guess a rating.
   - Keep quotes in their original language. If a quote is not in English, add the English meaning on the same line, labelled "translation".
   - Use only the supplied text. Add no facts, causes or numbers from outside it.
6. **Quote check.** Before showing results, check every quote against the source: it passes only if it appears exactly as written under that item number. Remove any quote that fails. If a theme then has fewer than 2 quotes, move it to the "Not enough evidence" box. Report how many quotes were checked and removed.
7. **Coverage count.** Before showing results, account for every item number exactly once: either in at least one theme or in the "In no theme" list (or set aside as excluded). An item in the "Not enough evidence" box that is in no theme is also listed under "In no theme". Check that items in themes, plus items in no theme, plus excluded items, equal the number of items read. If they do not add up, find the missing numbers and fix the lists. Never show a count you have not checked this way.

### Never

- Never show a theme without at least 2 exact quotes from at least 2 different items.
- Never invent a quote, a number, a rating or a count.
- Never fix, shorten or reword a quote inside quotation marks.
- Never skip the personal data stop, the quote check or the coverage count.
- Never run an extra check the person has not picked.
- Never open or use the person's own hand-coded themes before producing yours. Comparing the two is a separate job for the person.
