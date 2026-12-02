# discharge-question

People asking about a limit written on discharge paper.

The question does not add a number or a diagnosis.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/discharge-question
```

Manual:

```bash
cp -r skills/discharge-question ~/.claude/skills/discharge-question
```

## Command

```bash
python skills/discharge-question/scripts/check.py check skills/discharge-question/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
