---
name: ba-branch-creation
description: Use when the user wants a new git branch created before work starts. This skill verifies the repo is completely clean, updates the default branch from origin, proposes a branch name based on the task, confirms the exact branch name with the user, creates the branch, and continues work on it.
---

# BA Branch Creation

## When to use

Use this skill when the user asks to start work on a fresh branch or says the task should happen on a new git branch.

## Workflow

1. Check the repo state with `git status --short`.
2. If there is any output at all, stop and report an error.
3. Treat all of the following as blocking: modified files, staged changes, untracked files, deleted files, renamed files, or merge/conflict state.
4. Do not auto-stash, reset, clean, restore, or force-checkout to get around a dirty worktree.
5. Determine the base branch.
6. Use `master` if it exists.
7. Otherwise use `main`.
8. If neither exists, stop and ask the user which base branch to use.
9. Update the base branch before creating anything:
10. Run `git fetch origin`.
11. Switch to the base branch.
12. Run `git pull --ff-only origin <base-branch>`.
13. Propose a concise branch name that matches the user's requested work.
14. Confirm the exact branch name with the user before creating it.
15. If the requested branch name already exists locally or remotely, stop and ask whether to reuse it or pick a different name.
16. Create and switch to the new branch.
17. Do the requested work on that branch.

## Guardrails

- A dirty worktree is a hard stop.
- Do not branch from the current branch tip unless it is already the updated base branch.
- Do not create the new branch until the user confirms the name.
- Prefer `git switch` over interactive git flows.

## Typical Commands

```bash
git status --short
git fetch origin
git switch master
git pull --ff-only origin master
git switch -c <confirmed-branch-name>
```

If the repo uses `main` instead of `master`, substitute `main` consistently.
