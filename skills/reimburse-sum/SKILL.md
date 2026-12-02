---
name: reimburse-sum
description: "Checks a reimbursement email against the receipts. Use when requesting expense reimbursement."
license: MIT
---

# Reimbursement total

The receipt lines add up to the total requested.

This is for People submitting a reimbursement that has to add up. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste each line amount, then the total you want to state.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "name": "taxi",
      "amount": 24
    },
    {
      "name": "lunch",
      "amount": 16
    }
  ],
  "total": 40
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the lines and the total. Do not send it until the total matches.

Ask: Ship it, or change it?
