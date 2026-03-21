---
name: ba-install-skills
description: Install one or more skills from a GitHub repository for Codex, Claude Code, or both. Accept repository input as owner/repo, GitHub HTTPS URL, or GitHub SSH URL. If the user names skills, install only those skills; otherwise discover and install every skill directory that contains SKILL.md. Ask whether to target Codex, Claude, or both when unspecified. If the repo contains no skills or a requested skill is missing, report that clearly. If an install already exists, stop and suggest ba-update-skills or ba-sync-skills instead of overwriting.
---

# BA Install Skills

## Workflow

1. Ask which target to manage if the user did not specify one: `Codex`, `Claude`, or `both`.
2. Normalize the repo input:
   - `owner/repo` -> `https://github.com/owner/repo.git`
   - `https://github.com/...` -> use as given
   - `git@github.com:owner/repo.git` -> use as given
3. Clone the repo into a temporary directory with `git clone --depth 1`.
4. Discover skills by finding directories that contain `SKILL.md`.
5. If the repo root itself contains `SKILL.md`, treat the repo root as one skill.
6. If no skills are found, report that clearly and stop.
7. If the user named skills, match by directory name and stop if any requested names are missing.
8. If the user did not name skills, select all discovered skills.
9. Install each selected skill by target:
   - Codex -> copy the entire skill folder to `~/.codex/skills/<skill-name>`
   - Claude -> copy the entire skill folder to `~/.claude/skills/<skill-name>` and create `~/.claude/agents/<skill-name>.md` as a symlink to `../skills/<skill-name>/SKILL.md`
10. If any selected destination already exists, stop and tell the user to use `ba-update-skills` or `ba-sync-skills`.
11. After each successful install, write `.skill-source.json` inside the installed skill folder with the original repo input, normalized remote, skill name, source path inside the repo, target, and install timestamp.
12. Summarize what was installed and tell the user to restart Codex and/or Claude Code.

## Guardrails

- Install only from GitHub repos.
- Copy complete skill folders, never partial contents.
- Manage files directly instead of delegating to another installer so the behavior stays the same for Codex and Claude.
- For Claude installs, keep the agent symlink pointed at the local installed skill folder, never at the temp clone.
- Do not overwrite existing installs in this skill.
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
