# Installation and use

Start with the [installation prompt](README.md). The two folders under [skills](skills) follow the [Agent Skills specification](https://agentskills.io/specification). Each contains one authoritative `SKILL.md`, the MIT license and optional display metadata in `agents/openai.yaml`. The workflows have no executable dependencies.

## Pick one location

Choose a folder the client reads in the environment where the agent runs. Project paths are relative to the working repository. User paths apply across local projects. Check the linked client guide for your version, trust settings and remote session support.

| Client and guide | Project | User |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills` | `~/.agents/skills` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills` | `~/.claude/skills` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills` or `.gemini/skills` | `~/.agents/skills` or `~/.gemini/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.agents/skills` or `.github/skills` | `~/.copilot/skills` |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills` or `.cursor/skills` | `~/.cursor/skills` |

For another Agent Skills client, use its documented import or skill directory. Multiple clients may read the same folder. Avoid installing duplicates across locations. A local installation may be invisible to a cloud agent.

## Install without a terminal

1. Download the repository ZIP from GitHub and review the extracted files. With an importer, select the individual skill folders if it accepts folders. Otherwise use a file manager.
2. Copy `skills/apple-release` and `skills/version-branch-workflow` into the chosen directory. Either works on its own. For example, one complete path is `.agents/skills/apple-release/SKILL.md`.
3. Skip existing names, including symlinks. For updates, compare the installed files with the new revision and preserve local edits. Keep the license with each copy.
4. Start a fresh session in the target project. Check the skill list or picker for both names. For example, use `/skills list` in Gemini CLI or look for `/apple-release` in Claude Code. If absent, check nesting, conflicts, workspace trust and skill policy. File presence alone proves only placement.

Ask in plain language, such as “Use apple-release to review the selected build without changing it.” If your client needs explicit selection, choose the skill in its own interface. To switch workflows manually, pass the platform, version/build, source commit, release evidence and allowed next step.

## Optional GitHub CLI

In a clean target Git project with [gh skill install](https://cli.github.com/manual/gh_skill_install) available, review the source and check for conflicts first. This example installs both skills in project scope for GitHub Copilot.

```sh
gh skill install hechen/apple-release-skills --all --agent github-copilot --scope project
gh skill list --scope project
```

Choose a different supported host with `--agent` if needed. The [CLI inventory](https://cli.github.com/manual/gh_skill_list) checks placement. Verify discovery in your client separately.

## Chat-only use

Attach or paste the relevant [release](skills/apple-release/SKILL.md) or [branch](skills/version-branch-workflow/SKILL.md) instructions. Include redacted build records, store snapshots, Git history or diffs and the desired stopping point. Ask for a plan and any missing checks. Never include credentials or signing files. Without a tool that can read current state, treat results as an assessment of the supplied evidence.
