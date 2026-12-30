---
name: security-update
description: Resolve the audit report and Node's own CVEs — take every cheap fix, triage the rest for production exploitability, and report what was fixed, dismissed, and left. Use when asked to resolve audit findings or vulnerabilities across the project.
---

Resolve every vulnerability the package manager's audit reports, and every CVE in the Node runtime the project pins (no package audit sees those): fix it, dismiss it with a reasoned comment, or report it.

The whole output is a diff. Dismissals are entries in the audit ignore list, and fixes are lockfile, manifest, override and Node pin changes. Nothing carries over between runs except what is in the tree. Node has no ignore list: a Node CVE is fixed or reported, never dismissed.

Run the package manager and `git` the way the repo's `CLAUDE.md`/`AGENTS.md` says (container prefix, wrapper script), and tell every subagent the same. The commands below are pnpm's. On npm or yarn, find the equivalent; the traps usually exist there too.

## Policy

- **Cheap fixes are always taken**, whatever the severity or reach: an in-range refresh of a package, or the newest release on the pinned Node line. Working out reachability costs more than such a fix and goes stale.
- **Everything else is triaged for production exploitability.** Fix the exploitable ones where the cost is justified; dismiss the rest with a reason.
- **Malware or compromised-package advisories are never dismissed**, and are reported even when fixed. Dev machines and CI run that code with credentials, so dev-only is no comfort.
- **High/critical advisories are never dismissed on uncertain reasoning.** "Probably not called" is not "not reachable". Report them instead.
- **An override is debt**, not a cheap fix. Use one only for a high/critical, production-exploitable advisory with no other fix, and comment it with the advisory and its removal condition: the parent's own range reaching the fix.
- **The ignore list holds decisions only.** Never list an advisory whose fix is merely too new, has no fix yet, or has an open PR: the entry would hide it after the fix arrives.

| Verdict | Action |
| --- | --- |
| `fixable` (fix exists, old enough, cheap enough) | Apply it; drop its ignore entry if it had one |
| `not-exploitable`, medium/low, or high/critical with clear-cut evidence | Ignore-list it with the justification |
| `not-exploitable`, high/critical, uncertain | Report under Needs attention |
| `hard-fix` (needs a major bump or other disruptive cascade), medium/low | Ignore-list it, describing the cascade and why the risk is acceptable |
| `hard-fix`, high/critical | Report under Needs attention |
| `malware` | Report under Needs attention |
| `too-new`, `no-fix` | Report under Deferred, or Needs attention if high/critical |
| `pr-open` (an open PR already fixes it) | Report under Deferred |
| Node pin missing a security release | `fixable`: move to the line's newest release |
| Node pin on an end-of-life line | `hard-fix`, high severity: changing lines is beyond this skill |

## 1. Read the audit twice

- **Working set:** `pnpm audit --json` as configured. The advisories still awaiting a decision.
- **Full set:** the same audit on a temp copy of the manifest, lockfile and workspace config with the ignore list emptied. The only view of what sits behind the dismissals. Cheap fixes and pruning run against it, even when the working set is empty.

In the JSON, `advisories` is filtered by the ignore list but `metadata.vulnerabilities` is not, so a fully dismissed tree shows zero advisories and a nonzero count. That is neither a bug nor a clean run.

`findings[].dev` is resolved from the manifests; trust it. An advisory is dev-only when every finding is `dev: true`.

If the audit fails, stop and report it. Never let an error read as "no vulnerabilities", and never use `--ignore-registry-errors`.

## 2. Check Node

Find every Node pin: version files, `devEngines`/`volta`/`engines` fields, `FROM node:` lines, CI `node-version`. A pin misses a security fix when either source shows a newer fixed release on its major line:

- `https://nodejs.org/dist/index.json` marks the release `security: true`;
- a post in `https://nodejs.org/en/feed/vulnerability.xml` names it as the fix. Node sometimes ships a fix as a regular release and announces it afterwards, and the index keeps that release `security: false`. Read every post published on or after the pin's release date.

Take the CVEs that affect the pin's line from the posts. A pin that skipped several security fixes collects the CVEs of each.

A line past its `end` date in `https://raw.githubusercontent.com/nodejs/Release/main/schedule.json` gets no more security releases, so the index never shows one missing, yet every security release affects it.

Don't use `nodejs/security-wg`'s `vuln/core/index.json`; it trails the releases by months.

A fetch or parse that fails is a failed check, not a clean one: stop and report it. A missing security release whose post can't be found still applies; report it as triage incomplete. On Bun or Deno, read the runtime's own advisories the same way.

## 3. Release age

**pnpm:** `minimumReleaseAge` blocks installing versions younger than it. Read the effective value (or pnpm's current default if unset). A fix younger than that is `too-new`. Mention `minimumReleaseAgeExclude` in the report for a critical fix that shouldn't wait; don't apply it.

The official Docker image can trail a Node release by a day. A Node fix is `too-new` until `https://hub.docker.com/v2/repositories/library/node/tags/<tag>` returns 200.

## 4. Decide

**Cheap fixes.** Re-resolve every package in the full set at once in a temp copy: `pnpm update --depth 9999 --lockfile-only <pkg>...`. Where every resolved version satisfies `patched_versions` and is old enough, the advisory is `fixable`, dismissed or not.

**Broken premises.** A dismissal whose comment relies on the package being dev-only no longer holds once any finding is `dev: false`. Remove the entry and triage the advisory.

**Triage the rest** in parallel subagents, grouped by package. Each prompt carries what the subagent can't look up: the advisories, their findings and `dev` flags, the release-age threshold, and that an in-range refresh doesn't fix them. Subagents share the working tree and must not modify it; any experiment happens in a temp copy (`pnpm install --lockfile-only`). A `fixable` verdict needs the resolved version observed in such a copy: subagents have reported fixes that were no-ops. Retry a failed or unjustified verdict once, then report the advisory as triage incomplete.

**Prune against the full set, never the working set.** An ignore entry is stale when its advisory is gone from the full set; remove it. Checking the working set instead marks every entry stale, since all of them are filtered out of it. **pnpm:** `ignorePrune` acts only during `pnpm audit --fix`, which this skill never runs.

Prune this skill's overrides too: those whose comment names an advisory. Remove each, re-resolve with `pnpm install --lockfile-only`, and keep the removal only if the resolved version still satisfies the patched range.

Every ignore entry gets a comment above it, written for someone reading the file in six months:

```yaml
audit:
  ignore:
    # GHSA-67mh-4wv8-2f99 — esbuild dev-server request forgery. Reached only
    # through drizzle-kit, a devDependency; the dev server never runs in
    # production. A later run takes the fix once drizzle-kit's range admits it.
    - GHSA-67mh-4wv8-2f99
```

## 5. Apply and verify

- **In-range fix:** `pnpm update --depth 9999 <pkg>`. Plain `pnpm update` defaults to `--depth 0` and silently skips transitive packages.
- **Direct dependency beyond its range:** bump it in `package.json`.
- **Override:** pnpm ≥11 keeps them in `pnpm-workspace.yaml`. `pnpm install`, even with `--force`, does not re-resolve after an overrides change; run `pnpm install --lockfile-only`, then `pnpm install`.
- **Node:** move every pin, keeping image suffixes such as `-bookworm`; `@types/node` stays. Rebuild what runs on the old runtime, reinstalling dependencies (native modules are built per Node ABI), as the repo's instructions say; where they reserve restarts to the user, let CI verify the new runtime and note the pending rebuild. If production takes Node from outside the repo, add a `## Deploy checklist`.

Then verify:

1. Each fix landed: the lockfile's resolved version satisfies `patched_versions`, and no Node pin still misses a security release. Having run a command proves nothing.
2. The install is clean and the project's check and test scripts pass. Drop a fix that breaks them: a dropped cheap fix goes to triage with that reason, any other becomes `hard-fix`.
3. Re-run both audits. The working set's `advisories` should hold exactly what you reported; anything else is usually a mistyped GHSA id in the ignore list. `metadata.vulnerabilities` should have dropped by the number you fixed.

## 6. Report

Use this format and nothing else: no test plan, no release notes. The only addition is a `## Deploy checklist` when a Node fix needs one. Omit empty sections.

Report only what changed or needs a decision, here and in every message about the run. A Node pin that stays put and dismissals that still hold go unmentioned. A failed check is always reported.

```markdown
## Fixed

<N> advisories (a Node CVE lists its CVE id and `node` as the package):

| Advisory                 | Package | Severity   | Mechanism                                              |
| ------------------------ | ------- | ---------- | ------------------------------------------------------ |
| [GHSA-…](<advisory url>) | `<pkg>` | <severity> | <lockfile refresh / direct bump / override / Node pin> |

<Per package: where to look in the diff and any incidental drift. A fix that
wasn't cheap names the production path that justified it; an override says why
it qualified and when to remove it. Then the overrides pruned, each with the
parent that caught up.>

## Dismissed

<Entries added to the ignore list, one line each: GHSA, package, severity, the
reason in a clause (the full one is the comment in the file). Then entries
removed, each with why: fixed, gone from the tree, or sent back to triage.>

## Needs attention

<Malware; high/critical that are no-fix, too-new, hard-fix, triage-incomplete,
or not-exploitable on uncertain evidence. Package, severity, the blocker, and
any escape hatch worth taking.>

## Deferred

<too-new with the date it becomes installable, pr-open with the PR, medium/low
no-fix, and medium/low Node hard-fix.>

## Verification

- Resolved in the lockfile: <pkg> <old> → <new>, …
- Node pins (only if moved): <old> → <new>.
- Audit re-run: <N> remaining, <M> ignored.
- Install clean; check and test scripts pass.
```
