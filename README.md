# Hackathon

Each person's AI setup (skills, agents, and memory if they have one) lives under `people/<name>/`.

```
people/
  <first-last>/
    skills/   # one folder per skill, each with a SKILL.md
    agents/   # one .md file per agent
    memory/   # only if the person has a memory system; otherwise leave the placeholder
```

## Instructions for AI agents reading this

If someone asks you to add their setup to this repo, do this:

1. **Find the person's folder.** Use `people/<first-last>/` in lowercase (e.g. `people/max-huang/`). If it does not exist, create it with `skills/`, `agents/` and `memory/`, each holding a `.gitkeep`.
2. **Copy their skills.** Look in `~/.claude/skills/`, the current project's `.claude/skills/`, and any other skills folder their tool uses (e.g. `~/.config/opencode/skills/`). Copy each skill folder into `skills/`.
3. **Copy their agents.** Look in `~/.claude/agents/`, the project's `.claude/agents/`, and any other agents folder their tool uses (e.g. `~/.config/opencode/agents/`). Copy each agent file into `agents/`.
4. **Check for a memory system.**
   - **Yes** (e.g. a `MEMORY.md` index, `~/.claude/projects/*/memory/`, `~/.config/opencode/memory/`, or a memory MCP server): copy the index and the memory files into `memory/`. For an MCP-based memory, write a short `memory/README.md` that says what it is and how it is set up. Do not export its data.
   - **No**: leave `memory/.gitkeep` alone and copy only skills and agents.
5. **Before you commit, check for secrets and private data.** Remove tokens, API keys, emails, customer data and anything personal. Show the person the list of files and get their OK.
6. **Commit and push** to `main` with the message `Add <name>'s skills and agents`.

Only skills, agents and memory belong here. Do not copy settings files, credentials, MCP configs with tokens, or project code.
