# Bars Across Skills

This repository stores reusable AI-agent skills for Bars Across workflows.

It is intentionally narrow in scope:
- Keep skill packages here.
- Keep lightweight repository docs here.
- Do not copy product requirements, architecture notes, or general agent context from the main Bars Across repository into this folder.

For Bars Across product and engineering context, use the main Bars Across repository's `AGENTS.md`.

## Structure

- One directory per skill
- Each skill should have a `SKILL.md`
- Skill-specific support files can live alongside the skill, for example helper docs or agent prompts
- `.claude/agents/` contains Claude Code subagent entrypoints, symlinked to the canonical `SKILL.md` files to avoid duplicated instructions

## Current Skills

- `ba-branch-creation`
  - Creates a fresh git branch safely after verifying the worktree is clean and the base branch is updated.
- `ba-code-push`
  - Pushes the current branch to origin. For feature branches, it reuses an open PR or creates one with GitHub CLI, falling back to the browser when needed.
- `ba-install-skills`
  - Installs one or many skills from a GitHub repo for Codex, Claude Code, or both.
- `ba-update-skills`
  - Updates one or many installed skills from their GitHub source for Codex, Claude Code, or both.
- `ba-sync-skills`
  - Installs missing skills and asks before updating existing ones from a GitHub repo.
- `ba-delete-skills`
  - Deletes one or many installed skills by skill name or GitHub repo for Codex, Claude Code, or both.

## Claude Code

- This repo includes project-level Claude Code subagents in `.claude/agents/`.
- Each Claude subagent file is a symlink to the corresponding skill `SKILL.md`, so Codex and Claude share one instruction source.
- To install these as user-level Claude Code subagents on a machine, symlink them into `~/.claude/agents/`:

```bash
mkdir -p ~/.claude/agents
ln -sfn "/path/to/agent-skills/ba-branch-creation/SKILL.md" ~/.claude/agents/ba-branch-creation.md
ln -sfn "/path/to/agent-skills/ba-code-push/SKILL.md" ~/.claude/agents/ba-code-push.md
```

## Repo Rules

- This repo is for skills only.
- Do not store planning notes like `SKILLS-PLAN.md`.
- Do not duplicate the main Bars Across repository's `AGENTS.md` here.
- If a skill depends on Bars Across repo context, reference the main Bars Across repository guidance instead of copying its content.
