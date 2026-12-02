# es-index-allow

People querying an index that exists.

Every index is on the cluster list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/es-index-allow
```

Manual:

```bash
cp -r skills/es-index-allow ~/.claude/skills/es-index-allow
```

## Command

```bash
python skills/es-index-allow/scripts/check.py check skills/es-index-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
