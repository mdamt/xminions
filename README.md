# xminions

xminions runs implementation tasks as unattended Claude Code minions, several at once, each in its own git worktree. A caller session splits the work, creates the worktrees, writes one brief per task and drops a request file into an inbox. The dispatcher starts one headless `claude -p` per task, collects each minion's commits and report, and writes a summary. The caller verifies the work, pushes and opens the pull requests. Minions never push.

xminions is for writing code only. Questions, plans and reviews belong elsewhere.

## A day with xminions

You keep one terminal open with `xminions` running, and you work in your usual Claude Code session. The minions run elsewhere, so your session stays free for the work that needs you.

### Morning

Start the dispatcher in a spare terminal and leave it there:

```sh
xminions
```

It prints a `HEARTBEAT` line every minute and costs nothing while idle.

### Handing out work

You have the issue list or plan in front of you, and some of it is routine: a migration, a new endpoint that follows an existing pattern, a batch of small fixes. In your Claude Code session, describe the work and say where it goes:

```
/xminion implement #412, #415 and #418 on top of release-2.3.
#415 needs a decision on the retry limit; I haven't picked one, so ask me.
```

The session reads the issues and the code, then for each task:

1. Creates a worktree on its own branch from `release-2.3`.
2. Writes a brief: the goal, the decisions already made, the files to read, the acceptance commands (tests, lint, build) and what not to touch.
3. Sends all three tasks as one request and waits in the background.

You go back to your own work: the design question, the review, the bug that needs you.

### Results

A few minutes later the session tells you what came back:

```
Request 20261216-101500-3fa: 3 tasks, 2 done, 1 question, cost $0.61

t1 #412  done      2 commits, 4 files, +120 -8   $0.24
t2 #415  question  "Retry limit: 3 with backoff, or configurable?"
t3 #418  done      1 commit, 2 files, +31 -2     $0.19
```

The session does not take the minions' word for it. For each done task, it:

- reads the diff;
- checks that only files in scope changed;
- reruns the acceptance commands;
- checks each claim in the report against the code.

If a claim does not hold, it says so and the task is redone. It does not push anything that fails these checks.

### Answering a question

Answer in the same session:

```
Make it configurable, default 3.
```

The session sends a follow-up that resumes the same minion session, so the minion continues with everything it already read. The answer comes back as another commit in the same worktree.

### Pull requests

Once you have looked at the verified diffs, ask the session to open the pull requests. It pushes each branch and writes the title and body itself. Minions cannot push, so nothing reaches the remote without going through your session first.

### Working on an existing pull request

The same flow works on a pull request that is already open, yours or a teammate's:

```
/xminion do PR 431: address the review comments and fix the failing lint job
/xminion finish PR 452, the remaining checklist items in its description
```

Minions cannot use `gh`, so the session gathers what they need first:

- the description and the open review threads;
- the failing CI job logs;
- the branch, checked out into a new worktree at the pull request's HEAD.

It then writes one brief per independent piece of work. Review comments on different files can go to different minions, in separate worktrees branched from the PR head. Work that touches the same files stays in one task. Each brief quotes the comment or the error, with `file:line`.

When the results come back, the session verifies them as usual. It then puts the commits on the pull request branch, cherry-picking them if more than one worktree was used, and pushes. It replies to each review thread it addressed, citing the fixing commit, and leaves resolving the threads to the reviewer. A comment the minion pushed back on, or one that needs a decision, comes to you first.

### End of the day

- `xminions status` shows anything still running.
- `xminions spend --since <date>` shows what the minions cost, by day and model. It also shows how much went to tasks that did not finish.
- Remove worktrees whose branches are merged. Neither xminions nor the minion removes them for you.

You can stop the dispatcher with Ctrl-C at any time. Minions still running carry on, and the next start picks them up.

### What to send and what to keep

Send xminions well-bounded work you can check from its output: code that follows an existing pattern, mechanical refactors, tests for existing code, small fixes with a clear acceptance command. Keep the work where the decisions are still open: design, debugging an unclear failure, anything that needs a conversation. A minion that meets an undecided question stops and asks rather than guessing, but a brief with the decisions already made gets better results.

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
