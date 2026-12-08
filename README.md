# Hackathon: 5-star agents

We are building a leaderboard and benchmark for "5-star" AI agents. Three steps:

1. **Collect** everyone's agents, the skills each one uses, and how each one handles memory.
2. **Assess the setup** with one shared rubric: `framework/rubric.md`.
3. **Run the agents on tasks** (`tasks/`) and score the results, to see whose setup actually works best.

**This repo is public.** Anything committed here can be read by anyone. Use made-up data in examples.

## Layout

```
framework/        # rubric.md (how to score) + scorecard-template.md
tasks/            # mock benchmark tasks, each with task.md + answer-key.md
examples/         # worked assessments, e.g. the same skill written weak vs strong
people/
  <first-last>/
    agents/
      <agent-name>/        # one folder per agent, named for its purpose
        README.md          # purpose, tool, model, example tasks, what 5-star looks like
        AGENT.md           # the agent definition, copied as-is
        skills/<skill>/    # every skill this agent uses
        memory/README.md   # memory setup, at the share level you choose
        scorecard.md       # scores from framework/rubric.md
    skills/                # optional: skills shared by more than one agent
```

One person can have several agents for different purposes (a code reviewer, a data profiler, a writer). Each agent can have several skills. See `people/_template/` for the skeleton.

## Instructions for AI agents reading this

You have been asked to add a person's agents to this repo, or to score them. Follow the steps in order.

### Add a person's agents
1. **Find the person's folder:** `people/<first-last>/`, lowercase. Create it if it does not exist.
2. **List everything they have before you copy anything.** Look in:
   - Agents: `~/.claude/agents/`, the project's `.claude/agents/`, `~/.config/opencode/agents/`, or wherever their tool keeps them.
   - Skills: `~/.claude/skills/`, the project's `.claude/skills/`, `~/.config/opencode/skills/`, plugin skills.
   - Memory: `MEMORY.md` indexes, `~/.claude/projects/*/memory/`, `~/.config/opencode/memory/`, memory MCP servers.
   - Instruction files that shape behaviour: `CLAUDE.md`, `AGENTS.md`.
3. **Group by purpose.** Show the person the list and ask which agents to submit and what each one is for. If they use one general setup with many skills, that counts as one agent.
4. **For each agent, copy `people/_template/agents/example-agent/` to `agents/<agent-name>/` and fill it in:**
   - `AGENT.md`: the agent definition as-is. With no agent file, use the relevant `CLAUDE.md` / `AGENTS.md`.
   - `skills/`: every skill the agent uses, with bundled files. A skill shared by several agents goes in `people/<first-last>/skills/` once.
   - `README.md`: purpose, tool, model, skills, 2-3 real example tasks, what a 5-star result looks like. Ask the person for anything you cannot find.
5. **Memory:** ask which share level they want (see `memory/README.md` in the template). Default to **Level 1, setup only**: describe the layout, when it is read and written, and the hygiene routine, without copying any memory content. If they have no memory, delete the `memory/` folder.
6. **Clean before committing.** Remove tokens, API keys, emails, customer or company-internal data (ticket details, Slack content, internal URLs) and personal details. Show the person the final file list and get their OK.
7. **Commit and push** to `main`: `Add <name>'s agents`.

### Score an agent
1. **Setup:** read the agent folder and score parts A, B and C of `framework/rubric.md`. Write `scorecard.md`.
2. **Tasks:** pick the tasks in `tasks/` that fit the agent's purpose and follow `tasks/README.md`. The agent under test must not read the answer keys.
3. Record each score with one line of evidence. Do not score your own output generously: quote the answer key.

Do not copy settings files, credentials, MCP configs with tokens, or project code.
