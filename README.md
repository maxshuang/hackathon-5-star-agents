# Hackathon: 5-star agents

We are building a leaderboard and benchmark for "5-star" AI agents. Step one is to collect everyone's agents, the skills each agent uses, and how each agent handles memory.

**This repo is public.** Anything committed here can be read by anyone.

## Layout

One person can have several agents, each with its own purpose. Each agent can have several skills.

```
people/
  <first-last>/
    agents/
      <agent-name>/          # one folder per agent, named for its purpose
        README.md            # purpose, tool, model, example tasks, what 5-star looks like
        AGENT.md             # the agent definition, copied as-is
        skills/
          <skill-name>/      # one folder per skill this agent uses
            SKILL.md
        memory/              # how this agent remembers things (optional)
          README.md
    skills/                  # optional: skills shared by more than one agent
```

See `people/_template/` for a filled-in skeleton.

## Instructions for AI agents reading this

You have been asked to add a person's agents to this repo. Do this:

1. **Find the person's folder:** `people/<first-last>/`, lowercase (e.g. `people/max-huang/`). Create it if it does not exist.
2. **List everything they have before you copy anything.** Look in:
   - Agents: `~/.claude/agents/`, the project's `.claude/agents/`, `~/.config/opencode/agents/`, or wherever their tool keeps them.
   - Skills: `~/.claude/skills/`, the project's `.claude/skills/`, `~/.config/opencode/skills/`, plugin skills.
   - Memory: `MEMORY.md` indexes, `~/.claude/projects/*/memory/`, `~/.config/opencode/memory/`, memory MCP servers.
   - Instruction files that shape behaviour: `CLAUDE.md`, `AGENTS.md`.
3. **Group by purpose.** Show the person the list and ask which agents to submit and what each is for. One person usually has several, for example a code reviewer, a data profiler and a ticket writer. If they use one general setup with many skills, that counts as one agent.
4. **For each agent, create `agents/<agent-name>/`:**
   - Copy the agent definition into `AGENT.md`. If there is no agent file (e.g. a plain Claude Code setup), copy the relevant `CLAUDE.md` / `AGENTS.md` instead.
   - Copy every skill the agent uses into `skills/<skill-name>/`, including bundled files. A skill used by several agents goes in `people/<first-last>/skills/` once. Name it in each agent's README.
   - Fill in `README.md` from the template: purpose, tool, model, skills, memory, 2-3 real example tasks, and what a 5-star result looks like. Ask the person for anything you cannot find.
5. **Memory:**
   - **Has memory:** fill in `memory/README.md` (type, structure, how the agent reads and writes it). Add a few example memory files with the real structure but made-up or generic content. Do not copy real memory files.
   - **No memory:** skip the `memory/` folder.
6. **Clean before committing.** Remove tokens, API keys, emails, customer or company-internal data (ticket details, Slack content, internal URLs) and personal details. Show the person the final file list and get their OK.
7. **Commit and push** to `main` with the message `Add <name>'s agents`.

Do not copy settings files, credentials, MCP configs with tokens, or project code.
