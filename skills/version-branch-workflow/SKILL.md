---
name: version-branch-workflow
description: Start or reuse a Git version branch, route feature PRs, cut a hotfix from live source, track submitted builds or reconcile a shipped revision across main and all active later versions.
license: MIT
---

# Version branch workflow

Use the project's branching contract. In a shipped-baseline workflow, main represents production and each active version has its own integration branch. If main is a development trunk or the project uses another convention, follow that model. Resolve conflicting evidence before changing shared history.

Use Git or equivalent repository and CI views. Without direct access, work from a redacted graph, branch tips, diffs, PR states and release records. State what is missing. Without write tools or fresh state, return a per-target plan with verification steps and leave execution pending.

## Map the release lines

1. Read repository instructions, release records, CI triggers, protections and PR policy. Inspect remotes, local and remote refs, worktrees, dirty files and in-progress operations. Check remote freshness within scope. Distinguish local work, open PRs and merged remote changes.
2. Identify the shipped baseline **per platform**, intended predecessor, target version and **every** active successor using release plans, branches and open PRs. Confirm ambiguous or apparently abandoned lines. Account for parallel maintenance and versions created from earlier snapshots. Lexical order and recent activity alone are unreliable.
3. Pin full commit IDs and expected target tips. A planning request stays read-only. Separate local changes, publishing branches or PRs, merging, tagging and triggering deployments. Act within granted authority and recheck affected refs, worktrees and policy before each mutation. Recompute on drift. Never force-push, reset shared branches, move release tags, discard user edits or bypass required review.

## Choose the starting point

- **New work.** Before implementation, resolve the next version's intended predecessor. That may be a specific revision of an unreleased version. Look for an existing remote or local version branch and verify its lineage. Reuse it without resetting it. If absent, create it from the agreed commit using local conventions. Start feature branches there and target feature PRs at that version branch. Verify the base and diff before publishing.
- **Hotfix.** Trace the affected live version/build back to its exact source using deployment evidence plus CI or archive provenance. Cut or reuse a patch line from that source even if main has advanced. Exclude unrelated work, keep the fix isolated and track it for all later active lines. If platforms differ, resolve which build is affected before choosing a base.
- **Candidate or submission.** Record platform, version, build, artifact or CI run, full source SHA, branch, timestamp and state. Append separate entries for replacements, submitted selections, approvals and live observations. Include review IDs when relevant. Never infer source from today's branch tip or move main on the strength of a beta, submission or approval.

## Establish release evidence

For an Apple release that still needs verification or delivery, look up `apple-release` in the client's skill list or read its SKILL.md from a trusted package if accessible. Pass the requested endpoint, allowed actions, platform, version/build, full SHA, CI or artifact evidence and any holds. Reuse verified results from the calling workflow. Resume here only for branch work already in scope.

If working alone, match the release system's selected build to immutable source records and check actual availability by platform. For Apple apps, compare the released build in App Store Connect with the public storefront version. Ask for dated, redacted evidence if access is missing. Keep unverified mappings pending. A branch operation grants no release permission.

## Reconcile verified production changes

Require a verified public or production observation tied to the exact build and immutable source. If the mapping is missing, report it and leave shared refs alone. For staggered platforms, record separate live SHAs and follow the repository's baseline rule. If a single baseline would misrepresent an unreleased platform and no policy resolves it, defer that update and report the decision needed. Continue independently safe analysis.

**Define the shipped change.** Compare the verified predecessor to the shipped SHA. Inspect the net diff, dependencies and merge history. Flag later commits on the release branch as excluded. Isolate functional changes including necessary resources, tests and migrations from release-only numbering, notes and configuration.

**Update the shipped baseline.** When main tracks production and still matches the predecessor, integrate the exact shipped commit using the allowed fast-forward or review process. Pin a separate integration branch at that SHA if the release line has moved. Verify the resulting tree and preserve the source mapping even on a squash. If main has advanced, determine what actually shipped and in what order. Never roll it back or import unrelated ancestry. Apply only missing applicable changes to a newer baseline when policy permits. If history and live evidence disagree, surface the discrepancy before updating main.

**Evaluate every later version independently.** Start from each target's own current tip. Do not merge one future branch into another to propagate a fix.

1. Check ancestry and compare patches (for example, `git merge-base --is-ancestor` and `git cherry`). Inspect current code, tests, subsequent edits and reverts. A reachable commit may have been undone. A different SHA may already deliver equivalent behavior through a cherry-pick, squash or rewrite.
2. If equivalent, record the proof and skip it. If missing, port just the required changes in dependency order. Use a traceable cherry-pick for clean isolated commits or adapt the net change when commits mix concerns. Investigate deliberate reversals and incompatible designs before reintroducing behavior.
3. Work in isolation from existing checkouts. Preserve target version/build, platform settings and future features. For an ambiguous conflict, leave the target intact, abort only your own in-progress operation if appropriate, report the affected files and decision, and continue with other targets. Never choose an entire side blindly.
4. Review the final diff against the original target tip, run relevant tests and verify the fix plus retained future behavior. Respect protected branches, required CI and reviewers. Create or reuse a narrowly scoped PR when authorized. Verify base, head and resulting remote state. A proposed PR is still pending until merged and checked.

## Resume safely

Re-read release evidence, tips, open or merged PRs and effective behavior on every run. Reuse existing work and retry only outstanding differences. Do not create empty commits, duplicate PRs or redundant tags. Keep release branches and worktrees unless cleanup is explicitly in scope.

Report the shipped build and SHA, excluded revisions and one row per baseline or successor with before/after SHA, evidence, action, test result and pending conflicts or reviews. Distinguish local results from verified remote integration.
