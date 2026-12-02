---
name: discharge-question
description: "Checks a discharge question against your own words. Use when asking what a discharge instruction means."
license: MIT
---

# Discharge question

The question does not add a number or a diagnosis.

This is for People asking about a limit written on discharge paper. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the draft. Do not add a number, a dose, or a diagnosis.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "anchor": "activity limit",
  "fact": "for Ada",
  "draft": "What activity limit did the paper set for Ada?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft. Add any real number yourself after the check, from the bottle, card, or form.

Ask: Ship it, or change it?
