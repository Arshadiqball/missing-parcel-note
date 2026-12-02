# missing-parcel-note

People whose tracking never showed a delivery.

The order number and the total are copied from the order page.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/missing-parcel-note
```

Manual:

```bash
cp -r skills/missing-parcel-note ~/.claude/skills/missing-parcel-note
```

## Command

```bash
python skills/missing-parcel-note/scripts/check.py check skills/missing-parcel-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
