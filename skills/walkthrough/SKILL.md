---
name: walkthrough
description: Walk the user through the branch's change in reading order, with a small sketch where it helps, and say why each choice beat the alternatives. Use when the user asks what changed or how the change works. Not for finding problems in it; use full-review for that.
---

Walk the reader through the net diff against the base branch, or the part they asked about. The base is the remote branch this one would merge into (`origin/main`), not the local copy. Describe the code as it stands, not the session that produced it.

- Order the steps the way the change is easiest to understand, usually from where the behavior starts to its edges, not file by file.
- For each step, say in a sentence or two what it does and why, and name the files or functions it touches. Wherever you weighed another approach or implementation, including ones you tried and dropped, name it and say why this one won, so the reader doesn't propose it again.
- Add a sketch to a step only where it says more than the prose, and at most one per step. Pick the smallest that makes the point:
  - a call tree for runtime control flow;
  - a `diff` of a call tree, component tree, or file tree, when the point is what changed in a shape that already existed;
  - pseudocode for logic;
  - a Mermaid sequence diagram for components passing messages.

  Keep only the calls, files, and states the point needs.
- Skip what the reader can't misread: renames, moved imports, mechanical updates. One closing line can list them.
