---
name: done
description: Run full-review, apply your own recommendations from it, and submit. Use when the branch is ready and the user trusts the agent's verdicts; to decide on the findings first, use full-review, then submit.
---

Run `full-review`, print its report in full, fix per your recommendations, then run `submit`. Invoking this skill is the user's go for those fixes, so after the report keep going instead of ending your turn.

Only the last message may be visible, so start it with the review report, unchanged, and one line on what you fixed and skipped, then `submit`'s report, despite its "nothing before or after it".
