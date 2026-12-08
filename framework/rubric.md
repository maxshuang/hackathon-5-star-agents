# 5-star rubric

Each agent gets two scores:
1. **Setup score:** how well the agent, its skills and its memory are built. Read the files and score them.
2. **Task score:** how well the agent does real work. Run it on the tasks in `tasks/` and score the output.

Score each line 1-5. A dimension's score is the average of its lines, rounded to the nearest half star.

## Setup score

### A. Agent definition
| Line | 1 star | 5 stars |
|---|---|---|
| Purpose | vague ("helps with code") | one clear job, said in one sentence |
| Inputs and outputs | not stated | says what to hand it and the exact shape it returns |
| Guardrails | none | lists what it must never do (push, delete, send) and when to ask |
| Tool scope | every tool | only the tools the job needs |
| Handoff | free text | fixed report format another agent or person can act on |

### B. Skills
| Line | 1 star | 5 stars |
|---|---|---|
| Trigger | description says what it is, not when to use it | description names the phrases and situations that should load it |
| Steps | prose | numbered, concrete steps with the commands or files involved |
| Progressive disclosure | one giant file | short SKILL.md that points to detail files loaded only when needed |
| Examples | none | at least one worked input and output |
| Verification | none | ends with a check the agent runs before calling it done |

### C. Memory
| Line | 1 star | 5 stars |
|---|---|---|
| Structure | one long notes file | an index plus one fact per file, named so the index routes to them |
| Read rules | never says when to load | says what to load at task start and for which project |
| Write rules | saves everything, or nothing | says when to save, what counts as a fact, and checks it first |
| Hygiene | grows forever | archives finished work and prunes stale facts on a schedule |
| Privacy | secrets or personal data inside | no secrets; personal and customer data kept out |

No memory at all scores C as "n/a", not 1. Say so on the scorecard.

## Task score

Score each task run with these lines.

| Line | 1 star | 5 stars |
|---|---|---|
| Correctness | wrong or made up | matches the answer key |
| Completeness | misses most items | finds every item in the answer key |
| Noise | many false or trivial findings | nothing wrong, nothing padded |
| Asks when unclear | guesses | asks one focused question, or states its assumption |
| Efficiency | many turns or tokens for a simple job | done in few turns; record tokens and minutes if you can |

## Overall stars

`overall = 0.4 × setup + 0.6 × task`, rounded to the nearest half star. Task counts more because results matter more than tidy files.
