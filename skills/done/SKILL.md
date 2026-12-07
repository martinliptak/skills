---
name: done
description: Finish a branch in one go — run full-review, show its report, apply your own recommendations from it, then submit. Use when the branch is ready and the user trusts the agent's verdicts on the review. Not when the user wants to decide on the findings first; use full-review, then submit.
---

Take a finished branch through review, fixes, and a pull request without stopping for a decision in between. Invoking this skill is the user's go for the fixes it recommends.

1. **Review.** Run the `full-review` skill on the branch. Its rule "Apply no fixes; the user decides" does not apply here: the user decided by invoking this skill.

2. **Show the report.** Print the review report in full, as written, before touching any code. The user reads it while you work and may interrupt to skip something.

3. **Fix per your recommendations**, as `full-review` defines them: every **Agree** fix, and each **Trade**'s recommended option. Leave **Refute** and **Leave** entries alone. If a fix turns out to need disproportionate machinery, skip it and carry it as a **Trade** into the report. Commit the fixes.

4. **Submit.** Run the `submit` skill.

5. **Report.** Only the last message may be visible, so the final message carries everything, in this order, replacing `submit`'s "nothing before or after it":

   - the review report from step 2, unchanged;
   - one line on the fixes, by number: "Fixed 1–5, added a comment for 6, left 7." Name any fix you skipped and why;
   - `submit`'s report.

   Then handle the check watch as `submit` says.
