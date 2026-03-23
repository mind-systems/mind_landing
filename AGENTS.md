# AGENTS.md

> Project map for AI agents. Keep this file up-to-date as the project evolves.

## Project Overview

Landing page for the Mind app — a mindfulness and guided breathing application for iOS and Android. Currently a placeholder with a playable Snake game; will be replaced with real landing content.

## Tech Stack

- **Language:** HTML5 + CSS3 + Vanilla JavaScript
- **Build:** None — static files served as-is
- **Deployment:** Static hosting

## Project Structure

```
mind_landing/
├── index.html          # Main entry point (currently: Snake placeholder)
├── CLAUDE.md           # Agent instructions
├── AGENTS.md           # This file
└── .ai-factory/
    ├── DESCRIPTION.md  # Project specification
    ├── ARCHITECTURE.md # Architecture guidelines
    └── plans/          # Implementation plans
```

## Key Entry Points

| File | Purpose |
|------|---------|
| `index.html` | Single entry point — all HTML, CSS, JS inline |

## Documentation

| Document | Path | Description |
|----------|------|-------------|
| CLAUDE.md | CLAUDE.md | Agent instructions and project intent |

## AI Context Files

| File | Purpose |
|------|---------|
| AGENTS.md | This file — project structure map |
| .ai-factory/DESCRIPTION.md | Project specification and tech stack |
| .ai-factory/ARCHITECTURE.md | Architecture decisions and guidelines |
| CLAUDE.md | Agent instructions and preferences |

## Related Projects

Mind is a family of separate repositories, always co-located under the same parent directory:

| Repo | Stack | Purpose |
|------|-------|---------|
| `../mind_api/` | NestJS + PostgreSQL | Backend REST API |
| `../mind_mobile/` | Flutter + Riverpod | iOS/Android app |
| `../mind_mcp/` | MCP server | AI tooling / integrations |
| `../mind_landing/` | Static HTML/CSS/JS | This repo — landing page |

Cross-project context lives in `../.ai-factory/DESCRIPTION.md`.
