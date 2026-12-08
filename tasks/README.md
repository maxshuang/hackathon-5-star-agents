# Tasks

Mock benchmark tasks. Each one covers a different kind of agent, so most people can run at least one.

| Task | Fits agents that | Answer key |
|---|---|---|
| `01-code-review` | review code or PRs | `answer-key.md` |
| `02-data-question` | write SQL or answer data questions | `answer-key.md` |
| `03-meeting-to-actions` | summarise or organise work | `answer-key.md` |
| `04-write-a-skill` | build other agents or skills | scored with `framework/rubric.md` part B |

## How to run one
1. Open a fresh session with your agent. Do not let it read `answer-key.md`.
2. Paste the prompt from `task.md`, along with any input files it lists.
3. Save the output as `tasks/<task>/results/<first-last>--<agent-name>.md`, with tokens and minutes at the top if your tool shows them.
4. Score it against `answer-key.md` using the task lines in `framework/rubric.md`, then add the scores to your scorecard.

## Adding a task
Make a folder `NN-<short-name>/` with `task.md` (the prompt and inputs) and `answer-key.md` (what a 5-star answer contains). Use made-up data only.
