# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Claude Code Plugin Marketplace** and educational reference for context engineering — the discipline of managing LLM context windows for production AI agent systems. The repo contains 13 markdown-based skills in `skills/`, 5 standalone example implementations in `examples/`, and a plugin marketplace definition in `.claude-plugin/marketplace.json`.

This is **not** a monorepo. There is no root-level build system. Each example project is independent with its own dependencies.

## Build & Test Commands

### llm-as-judge-skills (TypeScript, in `examples/llm-as-judge-skills/`)

```bash
cd examples/llm-as-judge-skills
npm install
npm run build          # tsc compilation
npm run typecheck      # tsc --noEmit
npm run test           # vitest (requires .env with API keys)
npm run test:watch     # vitest watch mode
npm run test:coverage  # vitest with v8 coverage
npm run format         # prettier
npm run dev            # tsx watch src/index.ts
```

Tests make real LLM API calls (60s timeout, 1 retry for flaky calls). Requires `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` in `.env`.

### interleaved_thinking (Python, in `examples/interleaved_thinking/`)

```bash
cd examples/interleaved_thinking
pip install -e ".[dev]"
pytest                 # pytest with pytest-asyncio
ruff check .           # linting (line-length=100, py310)
```

### digital-brain-skill (Node + Python hybrid, in `examples/digital-brain-skill/`)

```bash
cd examples/digital-brain-skill
npm run setup          # node scripts/setup.js
```

## Architecture

### Skill Structure

Every skill follows a strict layout:

```
skills/<skill-name>/
├── SKILL.md          # Main content (MUST be under 500 lines)
├── scripts/          # Python pseudocode demonstrations
└── references/       # Extended documentation
```

Skills use YAML frontmatter with `name` and `description` fields. The `description` triggers skill discovery — Claude loads only skill names at startup and activates full content on demand (progressive disclosure).

### Plugin Marketplace

`.claude-plugin/marketplace.json` groups skills into 5 installable plugins: `context-engineering-fundamentals`, `agent-architecture`, `agent-evaluation`, `agent-development`, `cognitive-architecture`. Each plugin maps to a set of skill directories.

### Example Projects

Examples are complete standalone implementations demonstrating skill application. `llm-as-judge-skills` is the most developed (TypeScript, Vitest tests, ESLint 9, Vercel AI SDK). `book-sft-pipeline` and `x-to-book-system` are primarily documentation/design specs.

## Contributing Rules

- New skills must use the template in `template/SKILL.md`
- SKILL.md files must stay **under 500 lines**
- Skill names use lowercase-with-hyphens
- Content must be platform-agnostic (no vendor lock-in)
- Write skill descriptions in third person ("Processes files..." not "I help you...")
- Update root `README.md` when adding new skills
- Add YAML frontmatter with `name` and `description` to every SKILL.md
