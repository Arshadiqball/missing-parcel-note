---
name: missing-parcel-note
description: "Checks a missing-package note against the order. Use when writing a missing parcel claim."
license: MIT
---

# Missing parcel

The order number and the total are copied from the order page.

This is for People whose tracking never showed a delivery. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Order 5581. Order total 86. Last scan 2026-02-11.",
  "anchor": "order total",
  "fact": "order 5581",
  "draft": "Order 5581 never arrived. The order total was 86. The last scan was 2026-02-11."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
