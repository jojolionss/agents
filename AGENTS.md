# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **static content repository** (Claude Code Plugins Marketplace). It contains only Markdown files and one JSON configuration file — there are **no runnable services, no build system, no package manager lockfiles, and no test suite**.

### Key files

- `.claude-plugin/marketplace.json` — the single source of truth for all 67 plugins and their file references (agents, commands, skills)
- `plugins/` — 67 subdirectories, each containing `agents/`, `commands/`, and/or `skills/` folders with `.md` files
- `docs/` — documentation (plugins, agents, skills, usage, architecture)

### Lint / Validate

- **JSON validation:** `python3 -c "import json; json.load(open('.claude-plugin/marketplace.json')); print('OK')"`
- **Markdown lint:** `markdownlint README.md docs/*.md` (requires `npm install -g markdownlint-cli`; existing files have line-length warnings which are expected)
- **Reference integrity check:** validate that every path in `marketplace.json` (commands → files, agents → files, skills → directories) exists on disk. Skills are directories, not files.

### Build / Run

There is nothing to build or run. This repository is consumed by Claude Code's plugin system via `/plugin marketplace add wshobson/agents`.

### Testing

No automated test suite exists. "Testing" this repo means:
1. Validating `marketplace.json` is well-formed JSON.
2. Checking that all file/directory references in `marketplace.json` resolve on disk.
3. Optionally linting Markdown for formatting issues.

### Gotchas

- Skill entries in `marketplace.json` reference **directories** (e.g. `./skills/async-python-patterns`), not individual files. Each skill directory contains a `SKILL.md`.
- There is one known missing skill directory: `plugins/developer-essentials/skills/monorepo-dependency-management` (referenced in `marketplace.json` but absent on disk).
- The two GitHub Actions workflows (`.github/workflows/`) run on GitHub infrastructure only and cannot be tested locally.
