---
name: done
description: Run full-review, apply your own recommendations from it, and submit. Use when the branch is ready and the user trusts the agent's verdicts; to decide on the findings first, use full-review, then submit.
---

Run `full-review`, print its report in full, fix per your recommendations, then run `submit`. Invoking this skill is the user's go for those fixes, so after the report keep going instead of ending your turn.

Only the last message may be visible, so make it, in this order and despite `submit`'s "nothing before or after it":

1. The walkthrough under a `## Walkthrough` heading: the pull request's Approach section, unchanged, or if it has none, one written as the `walkthrough` skill describes.
2. The review report, unchanged.
3. One line on what you fixed and skipped.
4. `submit`'s report.
