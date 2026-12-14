---
name: finishing-a-development-branch
description: Use when implementation and validation are complete to report the uncommitted handoff and await explicit git instructions
---

# Finishing Development

## Core Rule

Verify the work and leave it uncommitted in the currently open branch. Never
commit, stage, create or switch branches, create worktrees, push, merge,
rebase, open a PR, or discard changes unless the user explicitly requests that
exact operation.

**Announce at start:** "I'm using the finishing-a-development-branch skill to
validate and hand off the current working tree."

## Never-committed files are not yours to delete

A file that was never committed (anything `git status --porcelain` lists)
exists nowhere else: not on any branch, not in git history, not
recoverable. Do not delete it yourself, by any route: no `rm`, no
`git clean`, no `git stash`, no `git checkout`/`git restore`, no
`git worktree remove --force`. "Clean up", "remove the worktree" and
"delete the branch" do not cover these files. Only your human partner's
answer about these specific files does.

If you ask and get no answer (the question is skipped, the session is
non-interactive, or they don't reply), the answer is **keep them**: leave
the files and their worktree in place, and end your turn with the file list
and the question.

## Step 1: Verify

Run the project's appropriate focused checks, then lint, typecheck, or build
when relevant. If the change touches GitLab CI/CD YAML, run `glab ci lint` on
it (see verification-before-completion for templates without `stages:`). If validation fails, report the failures and stop.

## Step 2: Inspect Read-Only State

```bash
git status --short --branch
git diff --stat
```

Do not stage files while inspecting them.

## Step 3: Hand Off

Report:

- validation commands and results;
- files changed;
- current branch;
- that changes remain uncommitted;
- every deferred minor or parked finding a plan executor's final message
  listed, verbatim. If the user later asks for a PR, copy those lines into
  its description under "Deferred items".

Default outcome: keep every change as-is in the current working directory.
Do not present automatic merge, PR, branch, commit, discard, or cleanup
actions. If the user subsequently requests a git operation, execute only that
explicitly authorized operation after resolving its exact target.

If the user later asks to remove a worktree, first run
`git -C <path> status --porcelain -uall` and
`find <path>/.superpowers/sdd <path>/.superpowers/brainstorm -mindepth 1 -maxdepth 1 -type d`.
If either prints anything, those files and directories exist only there
(`git worktree remove` deletes `.superpowers/` without refusing): list them
and ask whether to move, commit, delete, or keep them before removing.
