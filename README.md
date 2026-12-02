# reimburse-sum

People submitting a reimbursement that has to add up.

The receipt lines add up to the total requested.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/reimburse-sum
```

Manual:

```bash
cp -r skills/reimburse-sum ~/.claude/skills/reimburse-sum
```

## Command

```bash
python skills/reimburse-sum/scripts/check.py check skills/reimburse-sum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
