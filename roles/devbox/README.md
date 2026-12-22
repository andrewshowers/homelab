# devbox

Toolchain for a VM where AI coding agents (Claude Code, Codex) work on
personal projects: base dev packages, the GitHub CLI, Node.js from
NodeSource, pnpm, Hugo extended, Playwright's Chromium system libraries,
pre-commit, the two agent CLIs and Rex. Works on amd64 and arm64. Pair it with `baseline` and `docker`
(see `playbooks/deploy-devbox.yml`).

The VM's network isolation is the security boundary. `devbox_user` keeps
its sudo and joins the `docker` group, which is root-equivalent anyway.

Claude Code and Codex are installed once and then update themselves:
Claude Code through its native installer into `~/.local/bin`, Codex from
npm with a per-user prefix (`~/.local`), so updates need no sudo. Debian's
`~/.profile` puts `~/.local/bin` on `PATH` at login. Where npm mustn't run
(`devbox_npm_blocked`), Codex comes from its pinned release build instead
and Playwright's system libraries through `pnpm dlx`.

Tested on Debian 13 (genericcloud image).

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `devbox_user` | `andrew` | The user agents run as. Must exist |
| `devbox_packages` | see `defaults/main.yml` | Base packages |
| `devbox_node_major` | `26` | NodeSource major version. nodejs is kept at the newest release of it, so changing this moves Node up or down |
| `devbox_deb_arch` | from the machine | `amd64` or `arm64`, for apt repositories and `.deb` downloads |
| `devbox_hugo_version` / `devbox_hugo_sha256` | `0.172.3` / checksums per Debian architecture | Hugo extended `.deb` from the GitHub release (on arm64 the plain build, which is the extended one) |
| `devbox_playwright_version` | `1.66.0` | Version whose `install-deps chromium` installs the system libraries, once per version |
| `devbox_install_pnpm` | `true` | Install pnpm for `devbox_user`: the standalone build from the GitHub release, unpacked under `~/.local/share/pnpm/<version>` and linked as `~/.local/bin/pnpm` (no npm) |
| `devbox_pnpm_version` / `devbox_pnpm_sha256` | `12.30.1` / checksums per architecture (`x64`, `arm64`) | The pinned build. A repo's `packageManager` field still selects its own version |
| `devbox_install_claude_code` | `true` | Install Claude Code for `devbox_user` |
| `devbox_install_codex` | `true` | Install Codex for `devbox_user` |
| `devbox_codex_source` | `npm` | `npm` (updates itself) or `release`: the static build from the GitHub release, pinned by `devbox_codex_version` / `devbox_codex_sha256` (per machine architecture), linked as `~/.local/bin/codex` |
| `devbox_agent_npm_blocked` | `false` | Puts shims that refuse `npm` and `npx` (and point at pnpm) first on agents' `PATH`, for repos that use pnpm |
| `devbox_npm_blocked` | `false` | Refuses npm and npx for everyone: Node's own are diverted (`dpkg-divert`) and the shims linked into `/usr/local/bin`. Needs `devbox_codex_source: release` and pnpm |
| `devbox_npm_shim_dir` | `/usr/local/lib/devbox/npm-shim` | Where the shims live |
| `devbox_install_rex` | `true` | Install [Rex](https://www.superlogical.com/rex/) from its apt repository (pinned above Debian's unrelated `rex` package) and a personal Rex server for `devbox_user`: socket-activated, started at boot through lingering, reached over SSH only |
| `devbox_rex_channel` | `stable` | Rex release channel: `stable`, `preview` or `snapshot` |
| `devbox_rex_skill` | `true` | Run `rex skill setup`, which installs Rex's skill for Claude Code |
| `devbox_denylist_src` | `""` | Directory on the controller holding `literal.txt` and `regex.txt`. Copied to the VM and set as `git config homelab.private`, so the private-strings pre-commit hooks work there. Empty skips it |
| `devbox_denylist_dest` | `~/.config/homelab-private` | Where the copy goes (the hooks read `<dest>/denylist/`) |
| `devbox_git_name` / `devbox_git_email` | `""` | Global git identity for `devbox_user`. Empty leaves it unset |
| `devbox_claude_settings` | attribution off, deny `gh pr merge` | Merged into `~/.claude/settings.json`; other keys kept, lists unioned |
| `devbox_codex_config` | `project_doc_fallback_filenames` | Top-level keys in `~/.codex/config.toml` (values are TOML) |
| `devbox_push_guard_repos` | `[]` | Clones (under the home) that get a pre-push hook refusing pushes to `devbox_push_guard_branches` (`main`, `master`); missing clones are skipped. It replaces any existing pre-push hook (and, with `devbox_agent_issue`, commit-msg hook) |
| `devbox_agent_issue` | `true` | Installs `agent-issue [--claude] [--model NAME] [--effort LEVEL] [--slot N] [--config KEY=VALUE]... [--headless] [--dry-run] NUMBER [REPO_DIR]` (`--config` passes `-c` settings to Codex). On an issue, Codex (or Claude Code) works it unattended in its own worktree under `~/agents/` and opens a PR; branches of the issue's closed PRs are deleted first. On a PR (or an issue with an open PR) it runs a refine pass: rebase onto the base if clean, then address feedback since the agent's last marked summary and unresolved threads. Only text from people with write access reaches the agent. Also installs a `commit-msg` hook in the guarded clones that adds `Co-authored-by` and `Agent: <cli>/<model>` trailers to commits made during a run |
| `devbox_agent_port_base` | `41000` | Run slot N may use ports base + 100·N to base + 100·N + 99 for local servers |
| `devbox_agent_coauthor` | `""` | `Name <noreply address>` for the `Co-authored-by` trailer; empty leaves it out |
| `devbox_agent_reviewers` | `[]` | GitHub logins asked to review the PR after each run (a new request, so a new notification, after every refine run) |
| `devbox_agent_defaults` | `{}` | Model and effort per CLI when a run names none (`{claude: {model: …, effort: medium}}`); unlisted CLIs use their own default |
| `devbox_agent_runner` | `false` | Installs `agent-runner` and a user timer that starts `agent-issue` runs from GitHub: issues assigned to the bot, comments starting with `@bot`, or the label `agent:go` (from people with write access). See [docs/agent-workflow.md](../../docs/agent-workflow.md) |
| `devbox_agent_runner_repos` | `[]` | Clones (under the home) it watches |
| `devbox_agent_runner_bot` | `""` | The bot account the devbox's `gh` is logged in as; empty turns off the assignment and mention triggers and the stale-PR rebase |
| `devbox_agent_runner_slots` | `{claude: 1, codex: 1}` | Runs of each pool at once. A pool is a CLI, or the pool a model alias names; a runner only starts and reaps items of its own pools, so runners on several machines can share repos |
| `devbox_agent_runner_default_cli` | `codex` | Agent when no label or earlier run says otherwise |
| `devbox_agent_runner_models` | `{}` | `model:<alias>` labels: alias → `{cli, model}`, optionally `pool`, `timeout_min` and `cli_config` (Codex `-c` settings, e.g. a local model provider). Keep it the same on every runner sharing the repos |
| `devbox_agent_runner_interval` | `2min` | Time between ticks |
| `devbox_agent_runner_timeout_min` | `60` | Time limit per run (an alias's `timeout_min` wins) |
| `devbox_agent_runner_worker_only` | `false` | Only claim and run: no trigger scan, no stale-PR rebase (a second runner beside a full one) |
| `devbox_agent_runner_where` | `the devbox` | Named in the comment a failed run leaves, as where its log is |
| `devbox_codex_rules` | forbid `gh pr merge`, `git push --no-verify` | Codex prefix rules in `~/.codex/rules/devbox.rules` (Codex's own `default.rules` is left alone) |

Logins (Claude Code, Codex, `gh`) are interactive and stay manual.

## Requirements

Collection `community.general` (`pipx`, `git_config`, `dpkg_divert`).
