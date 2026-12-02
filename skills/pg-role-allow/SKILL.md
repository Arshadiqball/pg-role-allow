---
name: pg-role-allow
description: "Checks that every role is on the cluster list and the statement does not create a superuser. Use when writing GRANT or SET ROLE."
license: MIT
---

# Postgres roles

Every role is on the cluster list. The statement does not say superuser.

This is for People granting to a role that already exists. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "app_reader",
    "app_writer",
    "migrator"
  ],
  "used": [
    "app_reader"
  ],
  "query": "grant select on invoices to app_reader"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
