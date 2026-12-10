---
name: rules
description: The house rules for the Otherside Transformation board - where each number comes from, what counts as active, how weeks work. Load BEFORE answering any question about the TS board numbers or men, and before any edit.
---

# Otherside TS board rules

- Data sources: **Notion CMS (Reborn CMS)** = the roster (coach, pod, program, cohort, strikes, status, Head of TS review). **GoHighLevel forms** = every weekly check-in (client form, coach form). Make scenario 9178167 copies GHL answers into Notion. The board reads both live.
- **Active** = Notion `Program Completion Status = Active`. Every percentage is out of all active men in view; men who did not report count as not attended.
- Weeks run Monday 00:00 to Sunday 23:59:59, **America/New_York**. One count per man per period.
- Always get numbers from the board tools (`scorecard`, `explain_metric`, `list_active_men`, `get_man`), never from memory. If a number looks wrong, run `data_health`, then `explain_metric` to see who is behind it.
- The "Head of TS review" is the Notion property **Adeyemi Review** (old name kept on purpose).
- Roster edits (strikes, status, coach, pod, notes, review) are done in **Notion with the person's own login** (skill `edit-man`), never through the board tool. The board tool only records All Men's call attendance (skill `all-mens-call`).
- Contacts are looked up in GoHighLevel with the leadconnector connector (skill `find-contact`). Do not edit GHL notes or tags unless the person explicitly asks.
- Before any change: show exactly what will change (old to new) and wait for a clear yes.
