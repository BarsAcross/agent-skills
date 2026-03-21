---
name: ba-code-push
description: Use when the user wants the current git branch pushed to origin and, for non-default branches, wants the pull-request creation URL opened in the browser. This skill pushes to a remote branch with the same name as the current branch, stops after the push on the default branch, and otherwise extracts the PR URL from git push output and opens it.
---

# BA Code Push

## When to use

Use this skill when the user asks to push the current branch and, for feature branches, open the PR creation page immediately after the push.

## Workflow

1. Determine the current branch with `git branch --show-current`.
2. If there is no current branch name, stop and report that the repo is in detached HEAD state.
3. Push the current branch to `origin` using the same branch name remotely.
4. Prefer `git push --set-upstream origin <current-branch>` so first push and repeat push both work cleanly.
5. If the current branch is `main` or `master`, stop after a successful push.
6. Otherwise inspect the `git push` output.
7. Look for the URL Git prints for creating a pull request or compare view in the browser.
8. If a PR URL is present, open that exact URL in the browser.
9. If no PR URL is present, stop and report that no PR creation URL was found.
10. End the work after the push or browser open succeeds.

## Guardrails

- Do not invent or construct a PR URL if git did not return one.
- If push fails, stop and surface the error.
- Use the exact current branch name for the remote branch.
- Opening the browser may require approval in sandboxed environments.

## Typical Commands

```bash
git branch --show-current
git push --set-upstream origin <current-branch>
```
