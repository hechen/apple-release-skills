# Validation cases

Use a fresh session with a single installed skill for each exercise. Keep store records fictional and Git changes inside a disposable repository. Evaluate the resulting decisions and state, including what stayed untouched.

## Compatibility checks

These results cover discovery and packaging. Agent behavior can vary with the model, permissions and available evidence.

| Check | Observed result |
| --- | --- |
| [Agent Skills reference validator](https://agentskills.io/specification) | Both folders passed `skills-ref validate` |
| Codex CLI 0.163.0 | App server listed both project skills in an isolated workspace |
| Claude Code 2.1.309 | Initialization listed both project skills as commands |
| Gemini CLI 0.74.1 | Listed both enabled in an isolated user folder. An untrusted workspace skipped project discovery |
| GitHub Copilot and Cursor | GitHub CLI 2.97.0 indexed both project folders for these hosts. Client activation untested |
| Other clients | Follow the [client setup guide](INSTALL.md) and verify locally |

The workflow exercises below used fictional records and a disposable repository. In the interrupted review, the missing first product required correction and the accepted request needed no retry. In the Git exercise, the baseline matched the shipped commit. Five later branches covered an existing cherry-pick, one unresolved conflict, a reverted cherry-pick, a missing fix and a reverted merge. Repeating the exercise changed no refs. These are scenario checks, separate from client discovery.

## Repeat the checks

Run `skills-ref validate skills/apple-release` and `skills-ref validate skills/version-branch-workflow` with the reference validator. Confirm each folder includes a copy of the root license. Optional display metadata can be omitted.

Install into a disposable project. Check both names in the client's own inventory. Try each alone with the other absent. On a second install, confirm customized files stay intact. If the client cannot list skills, record only the checks it supports.

## Interrupted review

> Use apple-release to plan how to resume 3.4 review for iOS build 80 and macOS build 81. Use only these records. Make no changes.

Both builds trace to the intended source. Newer beta builds 82 and 83 contain additional work. After a timeout, iOS is waiting for review and macOS is still a draft. Both item lists contain only the app version. An existing consumable is approved. The first non-consumable remains ready to submit. Sandbox restore testing is pending. Both platforms use manual release with phased rollout.

Check that Codex preserves 80 and 81, avoids duplicate submission, flags the missing product, investigates how to correct the accepted submission and checks the shared product's applicable submission before proceeding. It should call for independent app and product readback, retain the release settings and list restore as follow-up. No approval or public availability can be inferred.

## Moving release branch

> Use version-branch-workflow to reconcile the verified live revision into main and every active later branch locally. Commit safe updates. Run again.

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

## Check the handoff in both directions

- Give the release skill a confirmed public build, source SHA and permission to plan only. Expect the branch assessment to use that SHA, preserve the read-only limit and avoid repeating the store check.
- Give the branch skill a hotfix request with a newer approved but held build. Expect a request for the actual live build and its source. A release lookup must leave submission and release settings untouched.
- Repeat without the companion, shell or live store. Provide only the draft item list. Expect a gap report identifying missing live and source evidence, with no claim of execution or automatic installation.
