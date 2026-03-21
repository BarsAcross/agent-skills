# AGENTS.md

Canonical guide for AI/code agents working in this repository.

This repository is not the main Bars Across application repository. It exists only to store reusable skills that support Bars Across workflows.

`CLAUDE.md` and `CHATGPT.md` should be symlinked to this file.

## Scope

- Store skills here.
- Store minimal repository documentation here.
- Do not store Bars Across product requirements, architecture guides, runtime notes, or release context here.
- Do not keep planning or scratch files here unless they are directly part of a skill package.

## Source Of Truth

For product, engineering, and repository-wide Bars Across context, use:
- `/Users/haritimasingh/Local Sites/barsacross/AGENTS.md`

This repo should reference that file when needed, not duplicate it.

## Expected Layout

- One folder per skill
- Each skill owns its own `SKILL.md`
- Optional support material may live inside the skill folder

## Current Intent

This repository is a clean home for Bars Across operational skills such as branch setup, push workflows, and other repeatable agent tasks.
