# xminions

xminions runs implementation tasks as unattended Claude Code minions, several at once, each in its own git worktree. A caller session splits the work, creates the worktrees, writes one brief per task and drops a request file into an inbox. The dispatcher starts one headless `claude -p` per task, collects each minion's commits and report, and writes a summary. The caller verifies the work, pushes and opens the pull requests. Minions never push.

xminions is for writing code only. Questions, plans and reviews belong elsewhere.

## Contents

- `bin/xminions`: the dispatcher, a Python 3 script with no dependencies outside the standard library.
- `CLAUDE.md`: the rules every minion gets, appended to its system prompt.
- `skills/xminion/SKILL.md`: the Claude Code skill a caller session uses to send tasks and verify the results.

## Install

```sh
mkdir -p ~/.xminions ~/.local/bin ~/.claude/skills
ln -s "$PWD/CLAUDE.md" ~/.xminions/CLAUDE.md
ln -s "$PWD/bin/xminions" ~/.local/bin/xminions
ln -s "$PWD/skills/xminion" ~/.claude/skills/xminion
```

`~/.local/bin` must be on your `PATH`, and `claude`, `git` and `python3` must be installed.

## Authentication

Minions run with their own config directory, `~/.xminions/claude-home`, so they load no user `CLAUDE.md`, skills, hooks or plugins. A minion sees only `~/.xminions/CLAUDE.md` and the `CLAUDE.md` of the repository it works in.

At each start, the dispatcher copies the `env` block of `~/.claude/settings.json` into `~/.xminions/claude-home/settings.json`. Authentication then works in one of two ways:

1. If that `env` block sets `ANTHROPIC_BASE_URL`, for example a local proxy with its own headers, minions use it. The dispatcher refuses to start when the proxy does not answer.
2. Otherwise, log the minion config directory in once with `CLAUDE_CONFIG_DIR=~/.xminions/claude-home claude` and `/login`. The dispatcher refuses to start while it is logged out.

The dispatcher removes `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL` and `ANTHROPIC_CUSTOM_HEADERS` from the minion environment, so a value left in the shell cannot override the settings.

## Running

```sh
xminions                      # dispatcher, in the foreground; Ctrl-C stops it
xminions status               # queued and running tasks
xminions spend --since 2026-12-01 --by day,model
```

Ctrl-C leaves running minions alone, and the next start takes them over. Only one dispatcher runs at a time. `XM_MAX_GLOBAL` sets the number of minions running at once (default 10). `XM_ROOT` points the dispatcher at a separate state directory, which keeps tests away from live state.

## Requests

A caller writes `~/.xminions/inbox/<id>.json`, through a temporary name and `mv`:

```json
{
  "id": "20261216-101500-3fa",
  "from": "myrepo-1a2b3c",
  "timeout_min": 60,
  "max_parallel": 10,
  "shared_context": "What every minion needs.",
  "tasks": [
    {
      "task": "t1",
      "model": "sonnet",
      "cwd": "/abs/path/to/worktree",
      "base_sha": "<full sha of the worktree HEAD>",
      "goal": "One concrete outcome.",
      "context": "Decisions already made, and what not to touch.",
      "files": ["/abs/path/to/file.go:120-180"],
      "acceptance": ["go test ./pkg/..."],
      "out_of_scope": ["the API layer"],
      "lock": "",
      "max_turns": 200,
      "resume": ""
    }
  ]
}
```

The fields with rules attached are these:

- `model` is `sonnet` (the default), `fable`, `opus` or `haiku`.
- `cwd` is a worktree the caller created. It must be its root, be clean in tracked files, sit at `base_sha` and lie outside temp directories, because Claude Code does not load a repository `CLAUDE.md` there. No two running tasks may share a worktree.
- `acceptance` is required. The minion runs each command and quotes the output.
- `lock` names a shared resource such as a port. Tasks with the same lock run one at a time.
- `resume` is `<earlier-id>/<task>` and continues that minion's session, for example to answer its question.

## Results

Each minion writes `~/.xminions/outbox/<from>/<id>/<task>.md`, with `Status: done`, `blocked`, `question` or `failed`. The dispatcher writes `SUMMARY.md` in the same directory last. The summary's table comes from git and from the run's JSON output: model, status, HEAD, commits, diff size and cost. Below the table, the summary adds notes for a model mismatch, uncommitted changes, untracked files, permission denials and a `done` status with no commits. A refused request gets a `SUMMARY.md` that starts with `FAILED:`.

## Safety

Minions run in Claude Code's auto permission mode. The dispatcher blocks pushing and GitHub access in the minion environment, whatever the minion is told:

- Every push URL is rewritten to an invalid scheme through `GIT_CONFIG_*` variables.
- `gh` gets an empty config directory, and `GH_TOKEN` and `GITHUB_TOKEN` are removed.
- `git push` and `gh` are on the disallowed tool list.

Each task also has a turn limit and a wall-clock timeout.

## Spend

Every finished task adds one line to `~/.xminions/spend.jsonl`, with tokens, turns, duration, status, commits, diff lines and the cost that `claude -p` reports. That cost is Claude Code's own estimate at list prices. No dollar limit is enforced.

## State

Everything lives under `~/.xminions`: `inbox/` (with `processing/` and `done/`), `runs/<id>/<task>/` (prompt, JSON result, stderr), `outbox/`, `registry.json`, `spend.jsonl` and `hub.log`. If a registry entry is lost, the dispatcher rebuilds it at start from the run directory and never relaunches a minion blindly.
