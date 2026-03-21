---
name: ba-update-skills
description: Update one or more installed skills from a GitHub repository for Codex, Claude Code, or both. Accept repository input as owner/repo, GitHub HTTPS URL, or GitHub SSH URL, and also support updating by installed skill name when source metadata exists. For legacy `ba-*` installs with no source metadata, default to `BarsAcross/agent-skills`. If the user names skills, update only those skills; otherwise update every installed skill from that repo for the selected target. Ask whether to target Codex, Claude, or both when unspecified. If a requested skill is not installed, stop and suggest ba-install-skills or ba-sync-skills.
---

# BA Update Skills

## Workflow

1. Resolve the target first:
   - if the user specified `Codex`, `Claude`, or `both`, use that
   - if the user named installed skills but did not specify a target, inspect only these exact paths:
     - `~/.codex/skills/<skill-name>`
     - `~/.claude/skills/<skill-name>`
   - if all named skills exist only under one target, infer that target instead of asking
   - if they exist under both targets, under neither target, or the user did not name any skills, ask which target to manage
2. Resolve which installed skills to update:
   - if the user named skills, require those installed skill folders to exist for the selected target
   - if the user gave only a repo, match installed skills by `.skill-source.json` repo metadata within the selected target roots
3. If no installed skills match, stop and suggest `ba-install-skills` or `ba-sync-skills`.
4. Resolve the source repo:
   - if the user gave a repo, normalize it to a GitHub clone URL
   - otherwise read `.skill-source.json` from the selected installed skill folders to recover the source repo
   - if metadata is missing and every selected skill name starts with `ba-`, default the source repo to `BarsAcross/agent-skills`
5. If multiple selected skills imply different repos, stop and ask the user to narrow the request.
6. If a selected installed skill has no source metadata and no repo can be resolved, stop and tell the user to provide the repo or use `ba-sync-skills`.
7. Clone the source repo into a temporary directory with `git clone --depth 1`.
8. Discover remote skills by finding directories that contain `SKILL.md`.
9. For each selected installed skill, require a matching skill directory in the repo. If any are missing remotely, report that and stop.
10. Replace each selected installed skill folder with a fresh copy from the repo.
11. For Claude targets, refresh `~/.claude/agents/<skill-name>.md` to point to `../skills/<skill-name>/SKILL.md`.
12. Rewrite `.skill-source.json` with the latest repo and timestamp details.
13. Summarize what was updated and tell the user to restart Codex and/or Claude Code.

## Guardrails

- Update only existing installs in the selected target roots.
- Stop when a requested installed skill does not exist; do not silently install it here.
- Use `.skill-source.json` as the primary source-of-truth for repo matching.
- If the user supplied only a skill name, do not guess a repo when metadata is missing.
- Never scan the full home directory or unrelated locations such as cloud-drive mounts.
- Only inspect `~/.codex/skills`, `~/.claude/skills`, and `~/.claude/agents`, and prefer exact known paths over recursive search.
- For legacy `ba-*` installs with no `.skill-source.json`, use `BarsAcross/agent-skills` as the fallback source repo.

## Typical Commands

```bash
test -d ~/.codex/skills/<skill-name>
test -d ~/.claude/skills/<skill-name>
git clone --depth 1 <repo> <tmp-dir>
find <tmp-dir> -name SKILL.md
rm -rf ~/.codex/skills/<skill-name>
cp -R <skill-src> ~/.codex/skills/<skill-name>
rm -rf ~/.claude/skills/<skill-name>
cp -R <skill-src> ~/.claude/skills/<skill-name>
ln -sfn ../skills/<skill-name>/SKILL.md ~/.claude/agents/<skill-name>.md
```
