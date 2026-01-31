# Codebase Omniscient

A cross-platform AI skill for exhaustive codebase analysis and architectural comprehension. Works with **Claude Code**, **Google Antigravity**, and **VS Code Copilot**.

## What it does

When invoked, the AI performs a methodical multi-phase analysis:

1. **Structural Survey** — Maps directory tree, identifies entry points and project type
2. **Entity Extraction** — Catalogs all classes, functions, types, and their import relationships
3. **Deep Dependency Tracing** — Follows call chains 5+ levels deep, never assuming what code does without reading it
4. **Structured Report** — Produces architecture overview, data flow diagrams, dependency graphs, and pattern analysis

## Platform Compatibility

| Platform | Skill Location | How to Invoke |
|----------|---------------|---------------|
| **Claude Code** | `.claude/skills/codebase-omniscient/SKILL.md` | `/codebase-omniscient` or auto-detected |
| **Google Antigravity** | `.agent/skills/codebase-omniscient/SKILL.md` | Auto-detected by agent |
| **VS Code Copilot** | `.github/prompts/codebase-omniscient.prompt.md` | Select from prompt picker |

## Installation

### Claude Code

Copy to personal skills (all projects):
```bash
cp -r skills/codebase-omniscient ~/.claude/skills/
```

Or copy to project scope:
```bash
cp -r skills/codebase-omniscient .claude/skills/
```

### Google Antigravity

Copy to workspace:
```bash
cp -r .agent/skills/codebase-omniscient .agent/skills/
```

Or copy to global skills:
```bash
cp -r .agent/skills/codebase-omniscient ~/.gemini/antigravity/skills/
```

### VS Code Copilot

Copy the prompt file to your project:
```bash
mkdir -p .github/prompts
cp .github/prompts/codebase-omniscient.prompt.md .github/prompts/
```

### All platforms at once

Clone this repo into your project root — the files are already in the right locations:
```bash
git clone https://github.com/YOUR_USERNAME/codebase-omniscient.git /tmp/co-skill
cp -r /tmp/co-skill/.claude /tmp/co-skill/.agent /tmp/co-skill/.github .
```

## Repository Structure

```
codebase-omniscient/
├── .claude-plugin/
│   └── plugin.json              # Claude Code plugin manifest
├── skills/
│   └── codebase-omniscient/
│       └── SKILL.md             # Claude Code skill (canonical)
├── .agent/
│   └── skills/
│       └── codebase-omniscient/
│           └── SKILL.md         # Google Antigravity skill
├── .github/
│   └── prompts/
│       └── codebase-omniscient.prompt.md  # VS Code Copilot prompt
└── README.md
```

## License

MIT
