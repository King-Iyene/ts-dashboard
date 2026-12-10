---
name: edit-man
description: Change a man's strikes, program status, coach, pod, notes or Head of TS review in the Reborn CMS in Notion, using the person's own Notion login. Use when someone wants to raise/lower a strike, mark a man Completed/Dropout, reassign a coach or pod, or update notes.
---

# Edit a man in Notion

The board tool does not edit rosters. Use the **Notion** connector (the person's own login) on the Reborn CMS data source `collection://357c2386-6468-8066-ae97-000b50d3d704`.

1. Load the `otherside-ts-dashboard:rules` skill. Use `get_man` to confirm the right man and his current values.
2. Show the exact change (old to new). Strikes (`Number Of Strikes`, 0-10) and `Program Completion Status` need a reason; raising strikes also needs the justification written in the column "Define in clear terms, including any required evidence as to why you are giving a strike". Status changes alter who counts as active, so say so.
3. After a clear yes, update the Notion page with the Notion connector.
4. Read the page back to confirm. Tell the person the board shows Notion changes within about 15 minutes.
