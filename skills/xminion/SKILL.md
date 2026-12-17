---
name: xminion
description: Hand implementation tasks to xminions, which runs each one as an unattended Claude minion in a worktree you create, then verify the commits and open the PRs yourself. Use when told to "ask xminions to ...", "have xminions ...", "send this to xminions", "have minions implement ...", or to fan out several independent coding tasks, including the review comments and CI failures of an open PR ("ask xminions to do PR 431"). Not for questions, plans or reviews.
---

# Hand tasks to xminions

xminions runs implementation tasks only. Each minion is a headless `claude -p` with its own config directory (`~/.xminions/claude-home`), started in a worktree you created. It loads only `~/.xminions/CLAUDE.md` and the repository's `CLAUDE.md`, not your user `CLAUDE.md`, skills or hooks. A minion commits locally and writes a report. It cannot push or use `gh`. You verify its work, push and open the PR. Questions, plans and reviews go elsewhere, never to xminions.

## 1. Requester id

Generate one id per session and reuse it for every request. Say `xminion id: <from>` in your reply so it stays in the conversation:

```sh
echo "$(basename "$PWD")-$(openssl rand -hex 3)"
```

## 2. Check the dispatcher

The last `HEARTBEAT` line in `~/.xminions/hub.log` must be under 5 minutes old. If it is older or missing, tell the user to run `xminions` in a terminal. A request written now still waits in the inbox until it starts.

## 3. Split the work

Each task must stand alone: it does not need another task's output and does not touch the same files. A task that depends on another goes in a later request, sent after the first one returns. Every task is code that ends in commits; a task that only asks for an answer is refused.

When the work is an existing pull request ("do PR 431", "address the review on PR 431"), gather what minions cannot fetch, because they have no `gh`:

1. `gh pr view <n> --json headRefName,headRefOid,baseRefName,body` for the branch, the head SHA and the description.
2. The open review threads, from `gh api graphql` on `reviewThreads` (unresolved only), each with its path, line and comment text.
3. The failing CI jobs, from `gh pr checks <n>` and `gh run view <run> --log-failed`, trimmed to the error.

Base every worktree on the PR head (`git fetch origin pull/<n>/head`, then `worktree add -b <branch> <path> <headRefOid>`). Give each independent group of comments or failures its own task. Keep comments on the same file in one task. Quote each comment or error with `file:line` in the brief. A comment that asks for a decision, rather than a change, goes to the user instead of to a minion.

## 4. Create one worktree per task

Create the worktrees yourself, in the repository's usual worktree location and never under `/tmp`, `/private/tmp` or `/var/folders` (the repository `CLAUDE.md` does not load there). Each worktree is on its own branch, clean, at the base commit:

```sh
git -C <repo> fetch origin <base-branch>
git -C <repo> worktree add -b <branch> <path> origin/<base-branch>
git -C <path> rev-parse HEAD     # base_sha
```

Do not edit a worktree while its minion runs.

## 5. Write the briefs

Write each task as if to a contractor with no access to this conversation:

- `goal`: one outcome, stated concretely.
- `context`: decisions already made, why the change is needed, and what not to touch. Name functions, files and errors.
- `files`: absolute paths, with `:start-end` where it helps.
- `acceptance`: required. Commands the minion runs and you rerun, such as tests, lint and a build.
- `out_of_scope`: what the minion must leave alone.
- `model`: `sonnet` by default (also when the field is left out). `fable` or `opus` only when the user asks or the task needs deeper reasoning, `haiku` for trivial edits. `codex` and `glm` are not supported yet.

A decision you have not made goes in the brief as "not decided, stop and ask". The minion then stops with `Status: question` rather than guessing.

## 6. Write the request

Write `~/.xminions/inbox/<id>.json.part` with the Write tool, check it with `jq . <file>`, then `mv` it to `<id>.json`. The id is `$(date +%Y%m%d-%H%M%S)-<3 hex>` and must match the file name.

```json
{
  "id": "<id>",
  "from": "<from>",
  "timeout_min": 60,
  "max_parallel": 10,
  "shared_context": "<what every minion needs: the larger goal, the integration branch, conventions>",
  "tasks": [
    {
      "task": "t1",
      "model": "sonnet",
      "cwd": "<absolute worktree path>",
      "base_sha": "<full sha of the worktree HEAD>",
      "goal": "...",
      "context": "...",
      "files": ["/abs/path.go:120-180"],
      "acceptance": ["go test ./pkg/db/..."],
      "out_of_scope": ["the API layer"],
      "lock": "",
      "max_turns": 200,
      "resume": ""
    }
  ]
}
```

`lock` names a shared resource, such as a fixed port or a cluster. Tasks with the same lock run one at a time. `resume` is `<earlier-id>/<task>` to continue that minion's session, for example to answer its question. The new task must use the same worktree, with `base_sha` set to the worktree's current HEAD.

## 7. Wait

Use one background Bash call:

```sh
f=~/.xminions/outbox/<from>/<id>/SUMMARY.md; for i in $(seq 1 3600); do [ -s "$f" ] && { echo READY; exit 0; }; sleep 5; done; echo TIMEOUT
```

`SUMMARY.md` is written last. If it starts with `FAILED:`, the request was refused and no minion ran. Fix the request and send it again under a new id. `xminions status` shows the queued and running tasks.

## 8. Verify every task before using it

The summary's table comes from git and from the run's JSON output, not from the minion. Its dispatcher notes flag a model mismatch, uncommitted changes, permission denials and a `done` status with no commits. Then check each `done` task yourself:

1. `git -C <cwd> log --format='%H %s%n%b' <base_sha>..HEAD` shows the expected commits.
2. `git -C <cwd> diff <base_sha>..HEAD` touches only files in scope, with no build output and no binaries.
3. Every added comment is a short fragment at a branch or where a value comes from elsewhere. Full-sentence comments and comments that repeat the code get removed.
4. Rerun every acceptance command and compare the output with the report.
5. Check each factual claim in the report, such as `file:line` references, causes and "already failing" claims, against the code. One false claim means the task is redone or fixed by you.
6. When a diff needs a second opinion, get a review from another session or reviewer, never from xminions, giving the worktree path, `base_sha`, the goal and the acceptance commands.

For a `question` or `blocked` task, give the user the minion's stated need. Once it is answered, send a new request whose task sets `resume`.

## 9. Push and open the PR

Only after step 8: push the branch and open the PR yourself, with a title and body that follow the repository's conventions. For an existing pull request, put the verified commits on its branch, cherry-picking in order when several worktrees were used. Push to the PR's head branch, never force, and only if its head is still the `headRefOid` you started from. If someone pushed meanwhile, rebase the commits onto the new head locally, rerun the acceptance commands, then push. Reply to each addressed review thread with the fixing commit and leave resolving it to the reviewer. Tell the user about any comment the minion pushed back on.

Remove the worktree once the branch is merged or dropped. Neither xminions nor the minion ever removes it.

## Spend

Every finished task adds a line to `~/.xminions/spend.jsonl`. `xminions spend [--since YYYY-MM-DD] [--by day,model]` prints the totals, including spend on tasks that did not finish and cost per diff line. No dollar cap is enforced yet.
