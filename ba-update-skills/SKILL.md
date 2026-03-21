---
name: ba-update-skills
description: Update one or more installed skills from a GitHub repository for Codex, Claude Code, or both. Accept repository input as owner/repo, GitHub HTTPS URL, or GitHub SSH URL, and also support updating by installed skill name when source metadata exists. If the user names skills, update only those skills; otherwise update every installed skill from that repo for the selected target. Ask whether to target Codex, Claude, or both when unspecified. If a requested skill is not installed, stop and suggest ba-install-skills or ba-sync-skills.
---

# BA Update Skills

## Workflow

1. Ask which target to manage if the user did not specify one: `Codex`, `Claude`, or `both`.
2. Resolve the source repo:
   - if the user gave a repo, normalize it to a GitHub clone URL
   - if the user gave only installed skill names, read `.skill-source.json` from the installed skill folders to recover the source repo
3. If a named installed skill has no source metadata and no repo was provided, stop and tell the user to provide the repo or use `ba-sync-skills`.
4. Resolve which installed skills to update:
   - if the user named skills, require those installed skill folders to exist for the selected target
   - if the user gave only a repo, match installed skills by `.skill-source.json` repo metadata
5. If no installed skills match, stop and suggest `ba-install-skills` or `ba-sync-skills`.
6. Clone the source repo into a temporary directory with `git clone --depth 1`.
7. Discover remote skills by finding directories that contain `SKILL.md`.
8. For each selected installed skill, require a matching skill directory in the repo. If any are missing remotely, report that and stop.
9. Replace each selected installed skill folder with a fresh copy from the repo.
10. For Claude targets, refresh `~/.claude/agents/<skill-name>.md` to point to `../skills/<skill-name>/SKILL.md`.
11. Rewrite `.skill-source.json` with the latest repo and timestamp details.
12. Summarize what was updated and tell the user to restart Codex and/or Claude Code.

## Guardrails

- Update only existing installs in the selected target roots.
- Stop when a requested installed skill does not exist; do not silently install it here.
- Use `.skill-source.json` as the primary source-of-truth for repo matching.
- If the user supplied only a skill name, do not guess a repo when metadata is missing.

## Typical Commands

```bash
git clone --depth 1 <repo> <tmp-dir>
find <tmp-dir> -name SKILL.md
rm -rf ~/.codex/skills/<skill-name>
cp -R <skill-src> ~/.codex/skills/<skill-name>
rm -rf ~/.claude/skills/<skill-name>
cp -R <skill-src> ~/.claude/skills/<skill-name>
ln -sfn ../skills/<skill-name>/SKILL.md ~/.claude/agents/<skill-name>.md
```
