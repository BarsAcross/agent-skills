---
name: ba-sync-skills
description: Sync one or more skills from a GitHub repository for Codex, Claude Code, or both. Accept repository input as owner/repo, GitHub HTTPS URL, or GitHub SSH URL. If the user names skills, sync only those skills; otherwise discover and sync every skill directory that contains SKILL.md. Ask whether to target Codex, Claude, or both when unspecified. Install missing skills. If a selected skill already exists, ask the user whether to update it before replacing it.
---

# BA Sync Skills

## Workflow

1. Ask which target to manage if the user did not specify one: `Codex`, `Claude`, or `both`.
2. Normalize the repo input to a GitHub clone URL.
3. Clone the repo into a temporary directory with `git clone --depth 1`.
4. Discover skills by finding directories that contain `SKILL.md`.
5. If the repo root itself contains `SKILL.md`, treat the repo root as one skill.
6. If no skills are found, report that clearly and stop.
7. If the user named skills, match by directory name and stop if any requested names are missing.
8. If the user did not name skills, select all discovered skills.
9. Split the selection into:
   - missing installs that should be installed now
   - existing installs that require a yes/no update decision from the user
10. Ask the user whether to update the existing installs before replacing them.
11. Install missing selections using the same layout as `ba-install-skills`.
12. Replace approved existing installs using the same layout as `ba-update-skills`.
13. After each install or update, write `.skill-source.json` with repo, skill, source path, target, and timestamp.
14. Summarize what was installed, updated, or left unchanged and tell the user to restart Codex and/or Claude Code.

## Guardrails

- Install missing skills without asking again after the target is confirmed.
- Ask before replacing any existing install.
- If the user declines an update, leave that install untouched and continue with the rest.
- Keep Claude installs under `~/.claude/skills/` and Claude agent entrypoints under `~/.claude/agents/`.
- When checking whether a named skill is already installed, inspect only `~/.codex/skills/<skill-name>` and `~/.claude/skills/<skill-name>`.
- Never scan the full home directory or unrelated locations such as cloud-drive mounts.

## Typical Commands

```bash
git clone --depth 1 <repo> <tmp-dir>
find <tmp-dir> -name SKILL.md
cp -R <skill-src> ~/.codex/skills/<skill-name>
cp -R <skill-src> ~/.claude/skills/<skill-name>
ln -sfn ../skills/<skill-name>/SKILL.md ~/.claude/agents/<skill-name>.md
```
