---
name: finishing-a-development-branch
description: >
  Use this skill when implementation work on a branch is complete and you need to decide
  what happens to it. Triggers on "I'm done", "wrap this up", "finish the branch",
  "ready to merge", "create the PR", or the end of a plan's tasks. Verifies the branch is
  green, then by default merges into main and removes the branch and worktree (the
  Branch & Worktree Lifecycle rule in RULES.md); asks the user only when a stop condition hits.
---

# Finishing a Development Branch

Close out a branch deliberately. Verify first, then **finish it — merge into main and
clean up** — unless a stop condition applies. Leftover branches and worktrees are a bug:
the user cannot track many parallel ones. This default is a standing user instruction
(RULES.md → *Branch & Worktree Lifecycle*), so it counts as explicit approval to merge
locally and delete the merged branch/worktree.

## Production-Grade Operating Contract

- Read `../../../RULES.md` first and apply it as the baseline — especially the destructive-
  operation confirmation rule.
- Pair with `git-workflow` for branching/PR/conflict mechanics and `release-version`
  when the merge implies a release.
- Run `verification-before-completion` before this skill — finishing assumes the work is
  actually verified.
- **After the branch is finished**, if the work resolved a non-trivial bug, hand off to
  [`post-mortem`](../../communication/post-mortem/SKILL.md) to write the engineering record. If leadership /
  PM / cross-team needs a status update, hand the post-mortem (or the change summary) to
  [`management-talk`](../../communication/management-talk/SKILL.md) to reshape for the channel.

## Step 1 — Verify the Branch Is Green

- Working tree state is known (`git status`); no unintended files.
- Build, tests, lint/type-check run and pass (show output). If anything fails, **stop** —
  the branch is not finishable; return to debugging/TDD.
- The branch does only what the design/plan said. Flag scope creep.

## Step 2 — Summarize What Changed

Briefly: what was built, files touched, behavior changes, risks, and anything left for a
follow-up. The user needs this to choose well.

## Step 3 — Check Stop Conditions

Stop and ask the user (report the branch/worktree as left over — never leave it silently) if:

- verification failed or could not run;
- the merge conflicts with the default branch;
- the default branch has uncommitted changes, or another session is visibly working in it;
- the branch is shared with other people (others' commits, or a remote branch the team uses);
- the user asked for a PR, asked to keep the branch, or the repo's workflow requires PR review.

Otherwise go straight to Step 4 — do not ask "merge / PR / keep / discard?".

## Step 4 — Default Finish: Merge and Clean Up

1. Commit all work on the branch (no unrelated files).
2. Switch to `main` (or the repo's default branch) and merge the branch locally.
3. Re-run build/tests on `main`. If they fail, stop and report (the merge is a normal
   commit and can be reverted).
4. Remove the worktree: `git worktree remove <path>` (never `--force`), then `git worktree prune`.
5. Delete the branch: `git branch -d <branch>` (never `-D` — `-d` refuses unmerged work).
6. Show `git branch` and `git worktree list` in the final report.

- **Never push** or open a PR unless the user asked for that specific action.
- **Discard (throwing work away) is still a DESTRUCTIVE GATE:** it needs explicit, specific
  confirmation ("yes, delete branch X and discard its changes"). The default finish never
  discards — it only deletes branches whose commits are already merged.
- **Keep / PR:** only when the user asks or a stop condition applies; then summarize where the
  branch is and how to resume.

## Red Flags — STOP

| Thought | Reality |
|---------|---------|
| "Tests mostly pass, good enough to merge" | "Mostly" is not green. Finish or fix first. |
| "I'll ask merge / PR / keep / discard" | The user already decided: merge + clean up. Ask only on a stop condition. |
| "I'll leave the branch, the user can merge it" | Leftover branches/worktrees are a bug. Finish or report it. |
| "I'll push it too" | Merge is local. Push only when asked. |
| "Branch is junk, I'll delete it" | Discarding unmerged work is destructive. Explicit confirmation only. |
| "`-D` / `--force` is quicker" | `-d` and plain `worktree remove` are the safety net. Never bypass them. |
| "Force-push will clean this up" | Never force-push shared branches without explicit ask. |
| "It's done" (no run shown) | Verify first via verification-before-completion. |

## L5 Acceptance Gates

- Branch verified green (build + tests shown) before any finish action.
- A change summary with risks/leftovers was presented.
- Either the branch was merged into the default branch and its branch + worktree removed,
  or a stop condition was reported with the branch/worktree named as left over.
- `git branch` and `git worktree list` are shown in the final report.
- No push or PR without explicit user instruction; no `-D` / `--force`.
- Discard required specific confirmation and a check for unsaved work.

## Output Format

```markdown
### Branch Finish: <branch>
- **Verification:** build/tests → <result>
- **Summary:** what changed · risks · leftovers
- **Finish:** merged into <main> · branch deleted · worktree removed — or — stopped: <reason>
- **Leftovers:** `git branch` + `git worktree list` output
```

---

*Adapted from the Superpowers `finishing-a-development-branch` skill by Jesse Vincent
(MIT — github.com/obra/superpowers), reworked for the v1.1 contract.*
