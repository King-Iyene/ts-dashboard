---
name: find-contact
description: Look up a man or contact in GoHighLevel (the source that feeds the board) - their contact record, form submissions and notes. Use when someone asks what GHL has for a man or why a check-in is missing.
---

# Find a contact in GoHighLevel

1. Load the `otherside-ts-dashboard:rules` skill. Use the **leadconnector** connector (the person's own GHL login).
2. Search the contact by email first, then name. Read only; do not edit notes, tags or submissions unless the person explicitly asks and confirms.
3. Compare with the board: `get_man` shows the check-ins the board counted. If GHL has a submission the board does not, run `data_health` (usually a different email than the roster).
4. Report what GHL holds and any mismatch.
