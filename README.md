# Claude Config Template

This template is used to reuse Claude Code configuration across new projects. Copy the `.claude` directory into a new repository and adjust it to that project's stack.

## Goals

- Provide a shared, clear, and maintainable baseline configuration.
- Organize files by responsibility: rules, agents, skills, and settings.
- Avoid rewriting setup from scratch for every new project.

## Structure

```text
.claude/
├── CLAUDE.md
├── CLAUDE.local.md
├── settings.json
├── settings.local.json
├── memory.md
├── rules/
│   ├── workflow.md
│   ├── design.md
│   └── tech-defaults.md
├── agents/
│   ├── researcher.md
│   └── reviewer.md
├── skills/
│   └── shop-amazon.md
└── handoffs/
```

## How To Use In A New Project

1. Copy the entire `.claude` directory from this repository into the new project.
2. Open `.claude/CLAUDE.md` and update rules for the new project context.
3. Update `.claude/rules/tech-defaults.md` based on the actual stack if needed.
4. Add or update agents and skills based on team needs.

## Local/Private File Notes

These files are currently ignored by git:

- `.claude/CLAUDE.local.md`
- `.claude/settings.local.json`
- `.claude/memory.md`
- `.claude/handoffs/`

## Current Status

- Initial local commit is already created.
- GitHub remote is not connected yet.
- Ready to add remote and push once the repository URL is provided.
