---
name: all-mens-call
description: Record who attended the All Men's call for a week (paste the Zoom attendee list), or fix one man's attendance. Use when someone gives a list of names who attended, or says a man attended/missed the call.
---

# Record All Men's call attendance

1. Load the `otherside-ts-dashboard:rules` skill.
2. Work out the week (Monday to Sunday, New York time). Ask if unclear.
3. Call `record_all_mens_call` with the attendee names (or one man with `set_man_attendance`) **without** `confirm`. It matches names to the roster and returns matched / ambiguous / unmatched.
4. Show the person the preview: who matched whom (flag guesses such as nicknames), anything ambiguous or unmatched, and how many attended vs absent. Ask them to fix ambiguous/unmatched names.
5. Only after a clear yes, call again with `confirm=true`. Report `saved` and `verified`, then `all_mens_call_status` for the week to show the new percentage.
6. Mention the change id so it can be undone with `undo_change`.

A recorded roll call replaces the form answers for that week. Anyone not on the list counts as absent.
