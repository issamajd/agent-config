---
name: claude-review
description: >-
  Ask Claude Opus 5.5 for an independent code review of uncommitted work, a branch
  diff or a commit. Use when the user asks for Claude or Opus to review code,
  a second opinion or an independent model review. For both Opus and GPT, use
  `review-panel`. Keep ordinary reviews in Codex.
---

# Claude review

Run `scripts/review.py` beside this file with Python 3 from the target repository
root. It sends a Git patch to the signed-in Claude Code CLI. Opus can read and
search the checkout for context. It has no shell, write tools or MCP servers.

## Choose the patch

Use the requested scope. If unspecified, check `git status --short`. Prefer
uncommitted work when present. Otherwise compare HEAD with the project's default
branch. Verify the base ref locally.

```powershell
$review = "$HOME/.codex/skills/claude-review/scripts/review.py"
python $review --uncommitted
python $review --base origin/main --focus "Check retries after a partial failure"
python $review --commit abc1234
```

Use the installed skill path if Codex lives elsewhere. On macOS or Linux use
`python3 ~/.codex/skills/claude-review/scripts/review.py` with the same arguments.

- `--uncommitted` includes staged, unstaged and non-ignored untracked files.
  `--base` compares the merge base to HEAD. `--commit` uses the first parent.
- Check the file list before sending. Append `-- path1 path2` to narrow the
  review. Add `--preview` to inspect the exact patch locally. Exclude secrets
  and unrelated changes. Respect project restrictions on sharing code with Claude.
- Pass requirements and specific questions with `--focus`. Keep your own
  conclusions out of the prompt.
- Use `--effort high` to request high effort. Otherwise Claude uses its default.

## Panel reviews

When `review-panel` supplies a complete prompt and diff, use
`python $review --panel-context <path> --effort high` from the repo root.
The helper sends the file as the prompt. Use only the file you prepared for
this round. Omit Git scope flags, paths and `--focus`. Use `--preview` to
inspect the input locally. Return the raw findings to the panel coordinator.

## Verify the review

Run one command and follow the same shell session until it exits. The helper
checks Claude's reported model and times out after 25 minutes. Report a failed
run or empty scope explicitly. Never count either as a clean review.

Check each finding against the reviewed revision. For a historical commit, use
`git show <sha>:<path>` where the checkout differs. Lead with confirmed findings
by severity, link to the affected lines and explain the failure. Flag disputed
findings and coverage gaps. If nothing holds up, name the scope and say so.
Only edit code or post review comments when the user asks.
