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
