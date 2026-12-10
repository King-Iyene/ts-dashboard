---
name: weekly-review
description: Weekly review of the Transformation board - scorecard, who is at risk, who missed check-ins, data problems. Use for "how are we doing", "who needs attention", "any problems with the data".
---

# Weekly review

1. Load the `otherside-ts-dashboard:rules` skill.
2. `scorecard` for the week (and `compare_weeks` against the previous week).
3. `at_risk` and `missed_streak`; for each flagged man, `get_man` if detail is needed.
4. `missing_submissions` for the client and coach forms, grouped by coach.
5. `data_health` to catch emails that match nobody, men with no coach, or Make lag.
6. Summarise: headline numbers with status, the men to act on (with the reason for each), and any data problems. For any number the person doubts, use `explain_metric` to list who is behind it.
