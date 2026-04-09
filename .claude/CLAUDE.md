# CLAUDE Project Brain

This file stores project-level context and working rules for Claude Code.

## Project purpose
- Reusable baseline configuration for new projects.

## Core principles
- Keep changes small and explicit.
- Prefer strong typing.
- Avoid unnecessary refactors.

## How to use
- Copy the full .claude directory into a new project.
- Update rules and defaults to match that project's stack.

## Mandatory folder structure for all Claude-created config

Claude must always place new configuration files in the exact paths below.
Do not create config files outside this structure unless the user explicitly asks.

### Root files
- `.claude/CLAUDE.md`: project brain and project-level rules.
- `.claude/CLAUDE.local.md`: private local overrides.
- `.claude/settings.json`: shared permissions and hooks.
- `.claude/settings.local.json`: private local settings.
- `.claude/memory.md`: project-specific memory notes.

### Rules
- `.claude/rules/workflow.md`
- `.claude/rules/design.md`
- `.claude/rules/tech-defaults.md`

### Agents
- `.claude/agents/researcher.md`
- `.claude/agents/reviewer.md`

### Skills
- Reusable skill configs must be created under `.claude/skills/`.
- Example: `.claude/skills/shop-amazon.md`.

### Plans
- If a plan is part of this Claude config template, place it under `.claude/skills/` as a reusable procedure.
- Do not create ad-hoc plan config files in other `.claude` locations.
