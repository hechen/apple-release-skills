---
name: apple-release
description: Check Apple app release readiness, deliver a TestFlight build, submit to App Review, release an approved version or verify App Store availability. Use for a specific release or recovery after partial delivery.
license: MIT
---

# Apple release

Start with the requested stopping point and exact targets. “Ready?” and “verify” are read-only. For ambiguous “ship” requests, investigate first and resolve any material uncertainty before writing. Distinguish preparation, upload, distribution to named groups, review submission and public release. Permission for one stage does not imply the next.

Use available tools or supplied evidence. Without shell access, use repository views, CI records and archive reports. Without store access, request dated, redacted exports of the exact records needed. Distinguish supplied snapshots from current readback. If you cannot verify or perform a step, provide a decision, missing evidence and the next authorized action. Never request credentials or claim delivery from a plan.

## Establish the facts

- Read project instructions, release checklists, CI and existing Fastlane or store tooling. Inspect side effects including auto-submit, notifications, automatic distribution, signing changes, tags and pushes. Use the narrowest supported operation. If a lane exceeds authority, find a narrower path or report the gap.
- Match the intended account/team, app record, bundle IDs, targets, platforms, version, build, audience and storefronts. Check access without exposing secrets. Read current App Store Connect (ASC) state per platform. Keep **live**, **submitted**, **draft selection**, **beta** and **local candidate** separate. Never substitute the newest build. If evidence is missing, mark unknown and continue independent checks.
- Map each candidate to its full source commit through archive or CI records, build identifier and artifact digest where available. Check repository, branch, worktrees, dirty or generated inputs, dependencies, concurrent jobs and remote changes. Preserve other work. A moving branch or a clean checkout today cannot prove what was built. Before changing code, check the version branch or hotfix base as described below.
- Compare with the live predecessor and any intervening beta or rejected build. Identify what changed, what needs rebuilding, retesting or updating and what can be reused. Reuse an eligible processed build when identity, inputs and QA match. Metadata-only corrections may leave it valid. For binary changes or unreliable provenance, recover evidence or plan a clean build from the intended revision, rechecking build number availability. Do not rebuild or replace a selection without scope.

## Evaluate the requested stage

Scale checks to the change and destination. Separate blockers for this step from later requirements.

**Binary and QA.** Check current [upload requirements](https://developer.apple.com/support/upcoming-requirements/) and project policy. Verify the actual archive's configuration, Xcode and SDK builds, deployment targets, embedded versions, signing team, profiles, entitlements and extensions against the destination. Record host and test OS builds. Inspect changes to permissions, localized resources, migrations and capabilities. Run focused regressions on affected and oldest supported runtimes where available, plus current OS. Cover fresh install, upgrade, skipped onboarding, empty and populated user data as applicable, using safe fixtures. Distinguish simulator from device. SDK annotations and a newer simulator cannot confirm older runtime symbols. Verify fixes with the release-optimized binary on the affected OS before calling them fixed.

**Listing and compliance.** Compare the exact version and locale inventory to current ASC records. Check release notes, descriptions, links and live policies, screenshots and previews by device and locale, review access and instructions. Preserve originals and unaffected sets. Reconcile actual data flows, third-party SDKs, manifests, privacy answers and policy. Check current declarations, export compliance, agreements, pricing and territorial availability. Resolve uncertainty before making declarations or commercial changes.

**Purchases.** Reconcile IDs and types in code, configuration and the live catalog. Record evidence for no IAP when applicable. For each intended product check metadata, review materials, price, agreements, availability by territory and review state.

- Apply Apple's [submission rules](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-in-app-purchase/). Include the first product of each type with a new app version in the same submission. Check subscription group membership and include a subscription with each new group. Leave unchanged approved products out of routine resubmission.
- For affected flows, check lookup, localized price, purchase, cancellation, restore and entitlement persistence as relevant. Distinguish local fixtures, sandbox, TestFlight and production. Record unperformed runtime checks as follow-up. Missing runtime evidence alone does not block release or require an exception. Address actual failures, invalid setup and missing required submission items. A paid production test needs explicit permission.

## Act only within scope

Immediately before **each write**, re-read relevant remote state and check authority, identity, build/source, competing edits or jobs and downstream effects. If intent and reality differ, recompute the remaining work. Stop affected actions on unresolved drift. Prefer current [ASC guidance](https://developer.apple.com/help/app-store-connect/) and direct readback over stale tool assumptions.

- **Readiness.** Return a per-platform decision for the requested endpoint with evidence, gaps and smallest next steps. Make no changes.
- **TestFlight.** Upload only if needed. Verify processing and compliance. Prepare localized What to Test notes specific to this build's delta, paths and known issues. Confirm the intended internal or external audience, any beta review requirement and notification scope before distributing. Verify group access separately from processing, invitations and installation. Leave App Store review drafts untouched.
- **App Review.** Verify release timing and phased settings per platform, including any automatic publication effects. Resolve conflicts with a manual hold before submitting. Inspect the final submission items for the exact version, build, required IAP IDs, groups and unrelated items. Use ASC's website if the tool lacks visibility. Never submit an incomplete or unverifiable required set. After submission, read back the submission ID and items, app state and each product state independently.
- **Approved release.** Confirm the approved build, intended product approvals and sale setup, territories, timing and authorization per platform. Respect [manual or scheduled release](https://developer.apple.com/help/app-store-connect/manage-your-apps-availability/select-an-app-store-version-release-option/) and [phased rollout](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/). Do not accelerate a phase or release a sibling platform by inference.
- **Post-release verification.** Match ASC's released build to the public version in intended storefronts and check product availability separately. Report propagation gaps, rollout progress and runtime observations independently. Record live evidence per platform. Verification alone authorizes no Git writes.

## Coordinate with version branches

When branch work is in scope, look up `version-branch-workflow` in the client's skill list or read its SKILL.md from a trusted package if accessible. Pass the task, platform, version/build, full SHA, provenance, live status and allowed actions. Keep the same stopping point. Do not send the task back for a release check already completed.

- **Before development**, use the intended predecessor for a new version or the verified live build's source for a hotfix. If working alone, check existing branch lineage and reuse the correct branch or propose the exact base for creation.
- **After verified publication**, use the companion to reconcile the shipped SHA. If unavailable, compare only that revision against the production baseline and check each active later version independently for missing changes, equivalents and reversals. Preserve later work and branch protections. Return a reconciliation plan for any work outside your authority or evidence.

## Resume and report

After any write, read back the affected object by stable ID. On timeout or partial success, reconcile each target before retrying. Skip successes, retry only confirmed missing work within scope, and bound polling. If acceptance is uncertain, stop that write and record the next read instead of resending. Continue independent authorized work where safe.

Return a dated record per platform with app, version/build, source SHA and artifact link, checks and environment, submission and product IDs, requested versus observed state, public evidence, pending checks and next action. Preserve previous candidates and distinguish failed, pending, unknown and verified results. Use the project's private record if authorized. Keep credentials, signing material and personal data out.
