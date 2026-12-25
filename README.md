# Repo Gardener

[![Dario HP and phase](https://stan270.github.io/mitnc-world-3d/art/badge.svg)](https://stan270.github.io/mitnc-world-3d/)

[Simplified Chinese](README.zh-CN.md)

Help prune open-source projects as they sprout.

Repo Gardener is an agent skill that proactively tries out small, active open-source projects in their early stages. It finds reproducible problems worth fixing and gives the author a clear, focused issue. When appropriate, it follows through with a PR to fix the problem.

Issue counts aren't the goal. By default, aim for 2 to 4 genuine problems a day. Keep a few extra candidates on hand and file fewer issues if you find fewer real problems. Never pad the count with version numbers, typos, or feature requests disguised as bugs.

## How it works

1. Find candidates. Favor small, recently active projects that run locally in isolation and whose authors have publicly requested feedback.
2. Screen projects. First check repository rules, AI contribution policies, and existing issues and PRs. Check the local log for duplicates too. Once you decide which projects to test and support, star them before testing.
3. Try them out. Follow the README through the core workflow, then test edge cases involving installation, empty data, invalid input, state transitions, and recovery.
4. Verify independently. Every issue you plan to file needs the target commit, environment, minimal reproduction, and raw evidence.
5. File the issue. Cover one problem per issue and write as a user offering help. Before filing, use [Before You File](https://github.com/stan270/before-you-file) to check the target repository, draft, and tested commit. Keep the receipt with the draft.
6. Follow up. If the fix is clear, the change is small, and the issue spells out the expected behavior, open a PR right away. Wait for a reply if the author needs to decide, you've already asked whether they'd like you to fix it, or you're likely to duplicate someone else's work. If the author explicitly welcomes a fix, go ahead. If they decline, close the matter.

Look only for ordinary bugs, documentation problems, and usability issues suitable for public feedback. Do not seek out security problems or design security probes. If you happen upon a suspected security problem, stop that line of testing. Do not investigate further or count it toward the goal. Switch to an ordinary problem or another project.

## Usage

We recommend installing with a single GitHub CLI command in the target Git repository. The example uses Codex. For another agent, replace `codex` with the corresponding `--agent` value from the table.

```bash
gh skill install stan270/repo-gardener repo-gardener --agent codex --scope project
```

If you omit the version, `gh` prefers the latest Release and falls back to the latest commit on the default branch if there are no Releases. `--scope project` installs only in the current repository. Use `--scope user` to make the skill available across all projects for the current user.

**Compatibility matrix** (2026-12-14, `gh 2.102.0`). Installation from local source and the resulting files were verified in six separate empty Git repositories.

| `--agent` | gh installation test | Verified project installation path | Runtime test |
| --- | --- | --- | --- |
| `claude-code` | `--from-local` passed | `.claude/skills/repo-gardener/` | Untested |
| `codex` | `--from-local` passed | `.agents/skills/repo-gardener/` | Codex `0.177.1` passed a read-only test. The prompt did not name the skill. Codex selected `repo-gardener` on its own, used `cat` to read `SKILL.md`, and outlined the workflow. Exit code 0. |
| `gemini-cli` | `--from-local` passed | `.agents/skills/repo-gardener/` | Untested |
| `github-copilot` | `--from-local` passed | `.agents/skills/repo-gardener/` | Untested |
| `cursor` | `--from-local` passed | `.agents/skills/repo-gardener/` | Untested |
| `opencode` | `--from-local` passed | `.agents/skills/repo-gardener/` | Untested |

To install manually, copy the entire [`skills/repo-gardener/`](skills/repo-gardener/) directory to the path in the table. You can also skip installation and have the agent read [`SKILL.md`](skills/repo-gardener/SKILL.md) directly.

Then ask the agent to use Repo Gardener to find small projects, try them out, and prepare issues.

One agent can handle the entire process. When multiple agents collaborate, we recommend assigning search, initial testing, independent verification, and remote writes separately so that the person or agent who finds a problem doesn't also sign off on it.

## Principles

- Try the project yourself. Reading code alone is insufficient to claim you've found a bug.
- Gather evidence before drawing conclusions. Keep observations separate from inferences.
- Avoid overwhelming small-project authors. Usually file only the single most worthwhile issue per project in a round.
- Get user authorization before writing to external services. After filing, read the page back as the authoritative record and cross-check it against notification emails.
- Report any shortfall honestly. Never pad the count.

This project uses the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE): MIT-style terms for everyone except Anthropic and Claude, which are excluded parties under Section 2 of the license.
