# Apple release skills for Codex

Two independent skills for teams that ship Apple apps and maintain several versions at once. They guide Codex through decisions using your repository, checklists, CI, Fastlane lanes and store tools where available. Neither requires a particular release service or adds a pipeline.

| Skill | Example request |
| --- | --- |
| [Apple Release](skills/apple-release/SKILL.md) | `$apple-release Check whether iOS 4.2 build 50 is ready for App Review. Leave the draft untouched.` |
| [Version Branch Workflow](skills/version-branch-workflow/SKILL.md) | `$version-branch-workflow Plan a hotfix from the live Mac build. Main has moved ahead.` |

Use either skill alone. When both are installed, the release record connects them. The store check identifies exactly what shipped. The branch workflow uses that revision to reconcile the baseline and each later version.

## Install

From a reviewed checkout, copy one or both skill directories into your Codex skills directory. This shell example skips existing destinations, including symlinks. Remove a name from the loop to install just one.

```sh
(
  set -eu
  dest="${CODEX_HOME:-$HOME/.codex}/skills"
  mkdir -p "$dest"
  for name in apple-release version-branch-workflow; do
    if [ -e "$dest/$name" ] || [ -L "$dest/$name" ]; then
      echo "Skipped existing $name"
      continue
    fi
    mkdir "$dest/$name"
    cp -R "skills/$name/." "$dest/$name/"
  done
)
```

Open a fresh Codex session and look for the installed names in the skill picker. If missing, restart Codex and check the location of each `SKILL.md`. Copies stay at the installed revision. Review differences before updating an existing installation.

## Try it safely

Start with a read-only request. State the platform, version, build and stopping point. For example, “Distribute build 50 to internal QA only” and “Submit build 50 for review with manual release” authorize different actions. Check automated downstream effects before granting write access.

Use the [validation cases](VALIDATION.md) to try both skills without store access or production changes.

## License

[MIT](LICENSE). Each skill includes the same license so it can be shared separately.
