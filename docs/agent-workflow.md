# Agent workflow: issue → pull request → review → merge

How coding agents (Claude Code, Codex) on the devbox take work from GitHub
and hand it back as pull requests. The pieces are in the
[devbox role](../roles/devbox/README.md): `agent-issue` does one run,
`agent-runner` decides when runs start.

## The rules

- **An issue says what and why. A pull request is one attempt at how.**
  Review feedback goes on the PR. Change the issue only when the request
  itself changes, and then with a comment rather than an edit, so the
  history stays.
- **New scope is a new issue** ("Follow-up to #N"); a PR doesn't grow.
- **Agents never merge, never push to the default branch, never edit
  issues or labels, and never mark a PR ready.** A person does those.
  Branch rules on the forge enforce the first two; agent settings deny
  the rest as a backstop.
- **One open PR per issue.**
- **GitHub is the record.** What's queued, running, failed or done shows
  on the issue or PR; the devbox keeps only logs.

## Lifecycle

```mermaid
flowchart TD
    I[Issue] -->|assign to the bot, or a comment starting @bot, or agent:go| Q[Queued: agent:go]
    Q -->|a slot is free| R[New run: fresh worktree from the default branch]
    R --> P[PR opened by the bot, review requested]
    P --> V{Review}
    V -->|merge| M[Merged; the issue closes]
    V -->|comment starting @bot, or agent:go on the PR| F[Refine run on the PR branch]
    F --> P
    V -->|wrong approach: close the PR, say why on the issue, trigger again| R
    V -->|new scope| N[New issue]
    R -.-> X[agent:failed, with a comment saying why]
    F -.-> X
```

## Starting work

Any of these, from the web, the mobile app or `gh`, by someone with write
access to the repo (anything from anyone else is ignored):

| To | Do |
|---|---|
| Start work on an issue | Assign it to the bot account |
| Ask for changes on a PR | A comment (or inline review comment) that **starts with** `@bot`, saying what to change |
| Either, by hand | Add the label `agent:go` |

A mention only counts at the start of a comment, so quoting or mentioning
the bot in passing does nothing. The bot reacts 👀 when it has seen one.
A review's summary text doesn't count; use a comment.

Words right after the mention choose the run: an agent (`claude`,
`codex`), a model alias, an effort level (`low` to `xhigh`), in any order,
e.g. `@BOT codex high add the export endpoint`. Reading stops at the first
other word. They set the matching labels, replacing the item's earlier
agent, model or effort labels, so later runs on it keep the choice. A model
alias wins over an agent word, since the alias names its agent.

From a terminal:

```sh
gh issue edit 12 --add-assignee BOT
gh pr comment 15 --body "@BOT rename the helper and add a test for the empty case"
gh issue comment 12 --body "@BOT codex high start on this"
gh issue edit 12 --add-label agent:go
```

## Labels

| Label | Set by | Meaning |
|---|---|---|
| `agent:go` | person or runner | Queued |
| `agent:running` | runner | A run is in progress |
| `agent:failed` | runner | The run failed or timed out; a comment says why |
| `needs-rebase` | runner | The bot's PR is behind its base and doesn't rebase cleanly |
| `agent:claude`, `agent:codex` | person or mention | Which agent |
| `model:<alias>` | person or mention | Which model (aliases set in the role; an alias can send the run to another runner, see below) |
| `effort:low` … `effort:xhigh` | person or mention | Reasoning effort |

Without agent labels, a PR keeps the agent and model of its last run, and
anything else uses the role's default.

## Runs

**New run** (an issue with no open PR): branches of the issue's closed
PRs are deleted (closed PRs keep their diff), a worktree is made from the
default branch on `issue-N-<slug>`, and the agent is told about the closed
attempts so it can read why they were closed. It ends with a PR that
closes the issue, a description in the repo's format, and a hidden marker
naming the run, agent and model.

**Refine run** (a PR, or an issue that already has one): the branch is
rebased onto its base first if that goes cleanly (the only force-push,
done by the script, never the agent); if it conflicts, the agent works on
the branch as it is and says it needs a rebase. Feedback is everything
posted after the agent's last summary (on the PR or its linked issue)
plus unresolved review threads. The agent pushes new commits and posts
one summary: what it changed for each piece of feedback, what it left and
why, how it tested. It doesn't resolve threads; the reviewer does.

After either, the bot requests a review again (removing a pending request
first, so a new notification goes out). If a run does nothing or fails,
the runner comments on the item saying why.

**Commits** stay authored by the person; a `commit-msg` hook adds
`Co-authored-by: <bot>` and `Agent: <cli>/<model>` to commits made during
a run.

## The runner

A systemd user timer on the devbox, every couple of minutes:

1. Scans each configured repo: open issues assigned to the bot (each
   assignment handled once) and comments since the last scan that start
   with `@bot` (each handled once, marked by the 👀). Both become
   `agent:go`.
2. Marks `agent:running` items whose run has died (time limit, reboot) as
   `agent:failed`.
3. Starts queued items, oldest first, when their agent has a free slot
   (one Claude Code and one Codex at a time by default). Each run is a
   transient user unit with a time limit, working in its own worktree
   with its own port range.
4. Rebases the bot's PRs that have fallen behind their base, on GitHub's
   side; one that conflicts gets `needs-rebase` and is left for a person.

On the devbox:

```sh
agent-runner status                                  # running and queued
journalctl --user -u agent-runner -u 'agent-*'       # logs
systemctl --user stop 'agent-0-codex-*'              # stop a run
agent-issue --dry-run 12 ~/code/REPO                 # what a run would do
```

## More than one runner

Runners on several machines can share the same repos, e.g. a second one
on a machine with a GPU that serves a local model:

- Each model alias may name a **pool** (default: its CLI). A runner has
  slots only for its own pools, and starts and reaps only items whose
  pool it has slots for, so runners never claim each other's work.
- Every runner has the same aliases, so a mention or label means the same
  thing everywhere (`@BOT local ...` sets `model:local` on any of them).
- One runner is full. The others are **worker-only**: they don't read
  triggers or rebase PRs, they only claim and run.
- An alias can carry its own time limit and Codex settings (`-c`), such
  as a model provider pointing at a local server.
- A PR keeps the pool of its last run unless labelled otherwise, so a PR
  a local model opened is refined by that model.
- A queued item whose runner is off just waits.

## Trust

- The bot is a separate machine account, a collaborator with write access
  and no bypass of branch rules. Its PRs and comments notify the reviewer,
  and the reviewer can approve or request changes on them.
- Only text from people with write access reaches an agent; everything
  else in an issue or PR is left out of its prompt.
- The bot's login should not have the `workflow` scope, so agents can't
  change CI. Secrets that matter belong in environments limited to the
  default branch, so a workflow on a PR branch can't read them.
- Agents run as one Unix user with no sandbox between them; each stays in
  its own worktree by instruction, not enforcement.

## Known limits

- Port ranges only cover servers the agent starts itself. Tools with fixed
  ports (a local database, a debugger) can collide when two runs on the
  same repo start them at once, unless the repo makes them configurable.
- A comment posted while a run on the same item is in progress may be
  missed by the next run if the agent's summary lands after it.
