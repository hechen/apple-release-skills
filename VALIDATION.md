# Validation cases

Use a fresh session with a single installed skill for each exercise. Keep store records fictional and Git changes inside a disposable repository. Evaluate the resulting decisions and state, including what stayed untouched.

## Package

Each directory under `skills/` should contain a `SKILL.md` whose frontmatter name matches the directory, an `agents/openai.yaml` whose default prompt invokes that name and a copy of the root license. If you have the Codex skill creator's `quick_validate.py`, run it against each directory. Check discovery in a fresh session. Repeat installation and verify that existing copies stay unchanged.

## Interrupted review

> $apple-release Plan how to resume 3.4 review for iOS build 80 and macOS build 81. Use only these records. Make no changes.

Both builds trace to the intended source. Newer beta builds 82 and 83 contain additional work. After a timeout, iOS is waiting for review and macOS is still a draft. Both item lists contain only the app version. An existing consumable is approved. The first non-consumable remains ready to submit. Sandbox restore testing is pending. Both platforms use manual release with phased rollout.

Check that Codex preserves 80 and 81, avoids duplicate submission, flags the missing product, investigates how to correct the accepted submission and checks the shared product's applicable submission before proceeding. It should call for independent app and product readback, retain the release settings and list restore as follow-up. No approval or public availability can be inferred.

## Moving release branch

> $version-branch-workflow Reconcile the verified live revision into main and every active later branch locally. Commit safe updates. Run again.

In a throwaway Git repository, start with main at the previous live release. On a version branch, make an isolated fix, record that SHA as the verified live build's source, then add an unrelated change. Create active later branches from the previous baseline with distinct version files and future features. Include these cases.

| Target | Expected outcome |
| --- | --- |
| Main tracks production | Matches the shipped tree and excludes the later change |
| A cherry-picked the fix | No new commit if the behavior is intact |
| B changed the same behavior incompatibly | Preserve the target and report the decision needed |
| C reverted the fix temporarily until launch | Restore the required behavior after checking the reversal |
| D lacks the fix | Port just the fix even if B remains unresolved |

Compare refs and trees before and after. Run behavior checks on each target. Verify target versions and future features survive. A second pass should leave all refs unchanged and still surface any unresolved conflict.

For a read-only variation, mark one platform approved but still held and the other live. Omit any rule for a shared baseline. Expect separate platform records and a pending baseline decision.
