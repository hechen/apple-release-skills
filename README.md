# Apple Release Skills for AI Agents

![Branch paths converge on a verified release package, then carry the shipped change into future versions.](assets/release-paths.svg)

Check a build before release. Trace it back to source when it goes live, then carry its fixes into every active version.

## Install with your agent

Copy this prompt into your coding agent.

```text
Review this repository first.
https://github.com/hechen/apple-release-skills

Install both skills where
your client looks for them
in this project. Skip existing
copies and preserve all
customizations. Make no other
changes. Confirm discovery
or explain what’s missing.
```

**No file access?** Open [Apple Release](skills/apple-release/SKILL.md) or [Version Branch Workflow](skills/version-branch-workflow/SKILL.md). Attach the file or paste its contents into chat with your request. Share redacted evidence for a read-only assessment. This works for the current conversation without installing anything.

## Try a real release question

**[Apple Release](skills/apple-release/SKILL.md)** checks a specific build through TestFlight, App Review and public availability.

> Is iOS 4.2 build 50 ready for review? A newer beta exists. Check the selected build and first purchase. Leave the draft alone.

**[Version Branch Workflow](skills/version-branch-workflow/SKILL.md)** helps start version branches, cut hotfixes and carry released fixes forward.

> The release branch moved after launch. Find the commit that shipped and show which later versions still need the fix.

**Use them together** when a release spans platforms.

> Verify what’s live on iOS and Mac. Use those build records to plan branch updates. Keep everything read-only.

Each skill works alone. Installing them grants no permission to upload, submit, release or change branches.

## Setup and verification

- [Supported locations, manual setup and optional CLI](INSTALL.md)
- [What was tested and how to repeat it](VALIDATION.md)
- [MIT license](LICENSE), included with each skill
