# Repo Gardener

帮刚发芽的开源项目修枝。

Repo Gardener 是一个 Agent skill：主动试用刚起步、仍活跃的小开源项目，找出可复现且值得修的问题，给作者一份清楚、聚焦的 issue；适合时再进入 PR 流程，把问题真正修掉。

它不追 issue 数量。默认每天目标 2 到 4 个真问题，候选多备几个，真问题不够就少提。版本号、拼写和包装成 bug 的功能建议，都不拿来凑数。

## 怎么走

1. 找候选：优先作者公开求反馈、最近仍活跃、能在隔离环境本地运行的小项目。
2. 硬筛：先看仓规矩、AI 贡献政策、已有 issue 与 PR，并和本地台账去重。确定进入实测和支持名单的项目，先点 star 支持。
3. 真实试用：按 README 走完核心路径，再测安装、空数据、错误输入、状态切换和恢复等边界。
4. 独立验真：准备提交的问题必须有目标 commit、环境、最小复现和原始证据。
5. 提 issue：一个 issue 只讲一个问题，语气像来帮忙的使用者。提交前用 [Before You File](https://github.com/stan270/before-you-file) 核对目标仓、草稿和实测 commit，收据随稿保留。
6. 跟进：修法明确、改动小且 issue 里写清了预期行为，就直接提 PR。需要作者拍板、已问过作者要不要你来修或容易撞车时，先等回复。作者明确欢迎修复就直接修，说不用就结案。

这里只找适合公开反馈的普通 bug、文档问题和体验问题。不主动找安全问题，也不设计安全探测。偶然碰到疑似安全问题就停下这条线，不再追查，不计入目标，换个普通问题或换个项目。

## 使用

推荐在目标 Git 仓库中用 GitHub CLI 一键安装。下面以 Codex 为例，使用其他 Agent 时将 `codex` 换成表中对应的 `--agent` 值。

```bash
gh skill install stan270/repo-gardener repo-gardener --agent codex --scope project
```

不指定版本时，`gh` 优先取最新 Release，尚无 Release 时取默认分支的最新提交。`--scope project` 只安装到当前仓库，改用 `--scope user` 可供当前用户的所有项目使用。

**兼容矩阵**（2026-12-14，`gh 2.102.0`）。在六个独立的空 Git 仓库中，分别用本地源码实测安装并核对文件。

| `--agent` | gh 安装实测 | 项目级实测落点 | 运行时实测 |
| --- | --- | --- | --- |
| `claude-code` | `--from-local` 通过 | `.claude/skills/repo-gardener/` | 未验 |
| `codex` | `--from-local` 通过 | `.agents/skills/repo-gardener/` | Codex `0.177.1` 只读实测通过。提示词未点名技能，Codex 自行选中 `repo-gardener`，用 `cat` 读取 `SKILL.md` 并给出流程，退出码 0。 |
| `gemini-cli` | `--from-local` 通过 | `.agents/skills/repo-gardener/` | 未验 |
| `github-copilot` | `--from-local` 通过 | `.agents/skills/repo-gardener/` | 未验 |
| `cursor` | `--from-local` 通过 | `.agents/skills/repo-gardener/` | 未验 |
| `opencode` | `--from-local` 通过 | `.agents/skills/repo-gardener/` | 未验 |

手动安装时，复制整个 [`skills/repo-gardener/`](skills/repo-gardener/) 目录，按表中路径放置。也可跳过安装，让 Agent 直接阅读 [`SKILL.md`](skills/repo-gardener/SKILL.md)。

然后让 Agent 按 Repo Gardener 找小项目、实测并准备 issue。

单个 Agent 可以全程执行。多个 Agent 协作时，建议把搜索、初测、独立验真和远端写入拆开，避免同一个执行者既发现问题又给自己盖章。

## 原则

- 真实试用，不只读代码就宣称发现 bug。
- 证据先于结论，推断和实测事实分开写。
- 不淹没小项目作者，同一轮通常只提最值得修的一条。
- 对外写入先取得用户授权。提交后以页面回读为准，通知邮件用来交叉核对。
- 没达到目标数量就如实说明，不硬凑。

本项目采用 [MIT 许可证](LICENSE)。
