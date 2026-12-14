---
name: clean-up-merged
description: Remove what a finished piece of work left behind once its pull requests are merged, such as worktrees, branches, scratch databases, background servers and simulators. Use when the user asks to clean up, tidy up or free resources after a merge, or says the work is done.
---

# Clean up merged work

Remove only what this work created, and only once its PRs are merged. Other
sessions may share the machine, the checkout and the database server, so
anything you cannot trace to this work stays where it is.

## 1. List what the work created

Build the list from the session and its notes (memory, the project's effort
notes, the PR bodies), not from what happens to exist on disk:

- PRs, with their branches and bases, in every repo the work touched;
- worktrees and the branch each holds;
- scratch databases, Redis database numbers, queues or buckets;
- background processes (API, bundler, watchers) and the ports they hold;
- simulators or emulators it booted, and containers it started;
- uncommitted edits made only for testing (a seeded file, a local `.env`).

Something on disk that looks related but is not on the list: leave it and
mention it in the report.

## 2. Check before removing

- **PRs.** Each must be merged (GitHub: `gh pr view <n> --json state`). An open
  or closed-unmerged PR keeps its branch and worktree; report it.
- **Stacked PRs.** Before a branch goes, find open PRs based on it (GitHub:
  `gh pr list --base <branch>`). Retarget each to the default branch first:
  deleting a base branch closes the PRs stacked on it.
- **Worktrees.** `git status --porcelain` must be empty and
  `git log @{u}..HEAD` must show nothing. Uncommitted or unpushed work: stop
  and ask. Never touch the main checkout's branch or files: another session
  may be working in it.
- **Scratch edits.** Revert a test-only edit (`git checkout -- <file>`) before
  removing its worktree, so nothing of it survives in a stash or a commit.

## 3. Remove

Stop things before deleting what they use:

1. Background processes: stop the tasks this session started; for a leftover,
   kill only by its full path or command line, never by name alone. Confirm
   the ports are free (`lsof -iTCP:<port> -sTCP:LISTEN`).
2. Simulators and emulators this work booted: shut them down. Do not erase or
   delete them; they hold sign-ins and installed builds.
3. Scratch databases: `drop database <name> with (force)`. Never drop the main
   development database or one another session uses. Redis: `flushdb` on the
   database number this work used, never `flushall`.
4. Worktrees: `git worktree remove <path>`. Add `--force` only when the checks
   above passed and what blocks it is ignored files (`.env`, `node_modules`).
5. Branches: `git branch -D <branch>` in the repo the worktree belonged to,
   then `git push origin --delete <branch>` unless the host already deleted it.
6. Containers or a local stack this work started: stop them (keep volumes).
   One that was running before the work began stays running.

## 4. Report and record

Tell the user in a few lines what was removed and what was kept and why
(unmerged PR, unpushed work, something not traceable to this work). Update the
effort's notes or memory: mark it cleaned up and drop instructions that pointed
at what no longer exists.
