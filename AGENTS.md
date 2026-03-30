# AGENTS.md

## Cursor Cloud specific instructions

This is a **content-only plugin marketplace** for Claude Code. There are no build steps, no runtime services, no package dependencies, and no test suites.

### Repository structure

- `.claude-plugin/marketplace.json` — plugin registry (67 plugins, the single source of truth for what plugins exist)
- `plugins/` — 67 plugin directories, each containing `agents/`, `commands/`, and/or `skills/` subdirectories with Markdown definitions
- `docs/` — 5 documentation pages (plugins, agents, agent-skills, usage, architecture)
- 2 utility scripts exist in plugin skill directories (1 Python, 1 Shell) but they are example/template code, not project infrastructure

### Lint / Test / Build / Run

- **Lint**: Validate `marketplace.json` with `python3 -c "import json; json.load(open('.claude-plugin/marketplace.json'))"`. Validate shell scripts with `bash -n <script>`.
- **Test**: No automated test suite exists. Validation is done by checking that all file paths referenced in `marketplace.json` resolve to files/directories on disk (see contributing guide).
- **Build**: No build step.
- **Run**: No application server. The Python script at `plugins/llm-application-dev/skills/prompt-engineering-patterns/scripts/optimize-prompt.py` can be run as a smoke test (`python3` with `numpy` required).

### Known issues

- `plugins/developer-essentials/skills/monorepo-dependency-management` is referenced in `marketplace.json` but the directory does not exist on disk.

### Contributing

See `.github/CONTRIBUTING.md` for guidelines. New plugins go in `plugins/<plugin-name>/` and must be registered in `.claude-plugin/marketplace.json`.
