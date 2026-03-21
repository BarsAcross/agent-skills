---
name: ba-delete-skills
description: Delete one or more installed skills for Codex, Claude Code, or both. Accept explicit installed skill names, or a GitHub repository input as owner/repo, GitHub HTTPS URL, or GitHub SSH URL. If the user gives a repo, delete the installed skills whose source metadata points at that repo; if metadata is missing, fall back to matching installed skill names against skills discovered in the repo. Ask whether to target Codex, Claude, or both when unspecified. If no installed skills match, report that clearly.
---

# BA Delete Skills

## Workflow

1. Resolve the target first:
   - if the user specified `Codex`, `Claude`, or `both`, use that
   - if the user named installed skills but did not specify a target, inspect only these exact paths:
     - `~/.codex/skills/<skill-name>`
     - `~/.claude/skills/<skill-name>`
   - if all named skills exist only under one target, infer that target instead of asking
   - otherwise ask which target to manage
2. Resolve the installed skills to delete:
   - if the user named skills, match those names against installed target paths
   - if the user gave a repo, first match installed `.skill-source.json` repo metadata inside the selected target roots
3. If repo metadata does not identify any installed skills, clone the repo into a temporary directory, discover its skills, and fall back to matching by installed skill directory names inside the selected target roots.
4. If no installed skills match, report that clearly and stop.
5. Show the exact installed target paths that will be removed and ask for confirmation.
6. Delete by target:
   - Codex -> remove `~/.codex/skills/<skill-name>`
   - Claude -> remove `~/.claude/skills/<skill-name>` and `~/.claude/agents/<skill-name>.md`
7. Summarize what was deleted and what was not found.

## Guardrails

- Delete only paths inside `~/.codex/skills`, `~/.claude/skills`, and `~/.claude/agents`.
- Never delete by fuzzy path matching.
- For Claude, remove the agent symlink only if it resolves to the matching skill.
- Require confirmation before deleting anything.
- Never scan the full home directory or unrelated locations such as cloud-drive mounts.
- Only inspect the exact installed target roots and exact candidate skill paths.

## Typical Commands

```bash
git clone --depth 1 <repo> <tmp-dir>
find <tmp-dir> -name SKILL.md
rm -rf ~/.codex/skills/<skill-name>
rm -rf ~/.claude/skills/<skill-name>
rm -f ~/.claude/agents/<skill-name>.md
```
