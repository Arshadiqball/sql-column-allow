# sql-column-allow

People projecting columns from a known table.

Every listed column is on the table.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sql-column-allow
```

Manual:

```bash
cp -r skills/sql-column-allow ~/.claude/skills/sql-column-allow
```

## Command

```bash
python skills/sql-column-allow/scripts/check.py check skills/sql-column-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
