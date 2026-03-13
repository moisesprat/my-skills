# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A personal Claude skills library for Moises Prat. Skills are loaded into Claude Code, Claude.ai, and Cowork via the plugin marketplace mechanism.

## Skill Structure

Each skill lives in `skills/<skill-name>/` and must contain a `SKILL.md` with YAML frontmatter:

```markdown
---
name: skill-name
description: When and why Claude should use this skill.
---

# Skill Title
Instructions...
```

Skills are registered in `.claude-plugin/marketplace.json` under the `plugins[].skills` array.

## Adding a New Skill

1. `mkdir skills/my-new-skill`
2. Create `skills/my-new-skill/SKILL.md` with frontmatter (`name`, `description`) and instructions
3. Add `"./skills/my-new-skill"` to the `skills` array in `.claude-plugin/marketplace.json`
4. Commit and push

## Installing / Registering Skills in Claude Code

```bash
/plugin marketplace add /path/to/my-skills
/plugin install moises-skills
```

## Current Skills

- **prospect-ai** — ProspectAI multi-agent investment analysis system (CrewAI, Python). Project lives at `~/Development/ProspectAI/`.
- **ironman-report** — Ironman Klagenfurt 2026 training analysis script. Project lives at `~/Development/scripts/IronmanReport/`.

Each `SKILL.md` contains full usage context, file paths, commands, and configuration details for the respective project.
