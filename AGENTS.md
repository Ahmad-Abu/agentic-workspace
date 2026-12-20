# Workspace Instructions

This repository is the central agentic workspace.
- Agent personas and routing rules live in `./agents/`
- Reusable workflows and skills live in `./skills/`
- Long-term knowledge lives in `./memory/`
- Custom scripts and MCP servers live in `./tools/`

Before starting a task, check `./skills/` for a matching `SKILL.md`.

## Preferences & Output Style
- **Communication:** Direct and concise. Skip pleasantries and high-level summaries unless asked.
- **Code style:** Prefer readable, modular code over clever one-liners. Only add comments for non-obvious "why", never "what".
- **Tooling defaults:** Python with `uv` and type hints; TypeScript over plain JS; Docker Compose for local services.
- **Workflow:** State assumptions before making large refactors. Always include a quick verification step or test command.