---
name: weekly-status-update
description: Writes the user's weekly status update from their git commits and closed tickets. Use when the user asks for a "weekly update", "status update", "what did I do this week", or "write my standup summary for the week".
---

# Weekly status update

## Steps
1. Get the date range: default to Monday to today. Ask only if the user named a different week.
2. Collect commits: `git log --author="$(git config user.email)" --since=<monday> --pretty='%h %s'` in each repo the user names. If they name none, ask for the repos.
3. Collect closed tickets: use the issue tracker tool if one is connected. If none is, skip this step and say so.
4. Group the work by outcome, not by commit. Use at most 5 bullets, each starting with what changed for the reader.
5. Add "Next week" (up to 3 bullets) and "Blocked on" (only if something is blocked).

## Output
```
**Week of <date>**
Done
- <outcome> (<ticket or PR link>)
Next week
- <item>
Blocked on
- <item, who can unblock it>
```

## Example
Input: commits "fix null tier crash", "add tier tests", "bump deps"; ticket SHOP-12 closed.
Output bullet: "Fixed the checkout crash for customers with no tier, now covered by tests (SHOP-12)". "bump deps" is left out as noise.

## Before you finish
- Every bullet traces to a commit or ticket. Remove any that do not.
- No commit hashes or internal jargon in the text.
