# my-skills

Personal Claude skills for Moises Prat — portable across Claude Code, Claude.ai, and Cowork.

## Structure

```
my-skills/
├── .claude-plugin/
│   └── marketplace.json     ← registers this repo as a plugin source
├── skills/
│   ├── prospect-ai/         ← ProspectAI multi-agent investment system
│   │   └── SKILL.md
│   └── ironman-report/      ← Ironman Klagenfurt 2026 training analysis
│       └── SKILL.md
└── README.md
```

## Adding a New Skill

1. Create a new folder under `skills/`:
   ```bash
   mkdir skills/my-new-skill
   ```
2. Add a `SKILL.md` with frontmatter and instructions:
   ```markdown
   ---
   name: my-new-skill
   description: When and why Claude should use this skill.
   ---

   # My New Skill

   Instructions here...
   ```
3. Register it in `.claude-plugin/marketplace.json` under the `skills` array.
4. Commit and push.

## Using in Claude Code

Register this repo as a local plugin marketplace:
```
/plugin marketplace add /path/to/my-skills
```

Then install your skills plugin:
```
/plugin install moises-skills
```

## Keeping in Sync with Anthropic Skills

This repo is intentionally separate from the Anthropic `skills/` repo (upstream).
Pull upstream updates there independently — no conflicts here.
