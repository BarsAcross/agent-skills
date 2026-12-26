---
name: ba-code-push
description: Push the current Git branch to origin. For feature branches, reuse an open pull request or create one with GitHub CLI, falling back to the browser when needed. Use when the user asks to push the current branch.
---

# BA Code Push

## Push the branch

1. Read `branch=$(git branch --show-current)`. If empty, stop and report detached HEAD.
2. Run `git push --set-upstream origin "$branch"`. Keep the output for the browser fallback. If the push fails, stop and report the error.
3. Stop after a successful push to `main` or `master`, or if the user explicitly asked to skip PR creation.
4. Resolve the GitHub host and `repo` (`[HOST/]OWNER/REPO`) from `git remote get-url --push origin`. Check the default branch with `git ls-remote --symref origin HEAD` when the fetch and push destinations match, or verify it on the destination via GitHub CLI or the browser. Stop if the pushed branch is the default.
5. Set `base` to the user's requested target or the repository default. Reuse an open PR from this repository and branch, including a draft. If an explicit target conflicts with an existing PR, report the mismatch and link the PR without retargeting or duplicating it.

## Prefer GitHub CLI

Run these checks even when Git printed no PR link.

1. Check `command -v gh`, `gh auth status --hostname "$host"` and `gh repo view "$repo" --json defaultBranchRef`. If the CLI is unavailable, unauthenticated or cannot access the repository, use the browser fallback.
2. Look up open PRs, excluding identically named branches in forks. If a matching PR exists, return its URL and stop. The push already updated it. If the lookup fails, check in the browser before creating anything.

   ```bash
   gh pr list --repo "$repo" --state open --head "$branch" \
     --json url,baseRefName,isCrossRepository --jq '.[] | select(.isCrossRepository == false)'
   ```

3. If none exists, use the user's title and body or summarize the branch changes and checks. Submit the PR directly and return the URL printed by GitHub.

   ```bash
   gh pr create --repo "$repo" --head "$branch" --base "$base" \
     --title "$title" --body "$body"
   ```

4. If creation fails or the result is uncertain, repeat the lookup before trying the browser. Return any matching PR. If there are no changes to compare, report that and stop.

## Browser fallback

1. Open the exact GitHub PR or comparison URL from the push output for this repository. If Git printed none, navigate from the verified repository's **Pull requests** tab. Never invent a PR URL.
2. Check for an existing PR from the same repository and branch. If none exists, verify the head and base, enter the title and body, and submit **Create pull request**.
3. Report the confirmed PR URL. If browser access or submission is blocked, report the successful push and what remains. Distinguish an opened form from a created PR.
