# Global standards (judgement; mechanical rules belong in linters)

- Names say what a thing is in the project's vocabulary, not how it is stored.
- A function does one thing at one level of abstraction; a module hides a decision.
- Errors are handled where something useful can be done about them; never swallowed silently.
- No speculative generality: no parameters, hooks or abstractions the task did not need.
- Tests check behaviour through public interfaces; expected values come from an independent
  source (a literal, the spec), never recomputed the way the code computes them.
- No secrets, tokens or customer data in code, tests, fixtures or logs.
- New external input (HTTP body, query, file, message) is validated at the boundary.
- A value that is always the same is not a field: remove it end to end instead of hard-coding it.
- Throwaway scripts used during a run (probes, one-off queries, walk helpers) live outside the repo
  tree. Before committing, `git status` shows no untracked file the change did not mean to add.
- Don't reuse an existing analytics event, enum value or counter name for a new action: it silently
  changes what the old number means. Add a distinct name end to end, or don't count the new action.
- What a page shows based on today's date (upcoming, "next N", countdowns) has a test with a fixed
  `today` at the edges: the last day the data covers and the day after. A walk only proves the day it ran.
- Reporting a change visible on a shared environment names the exact screen and how to reach it (URL
  or user action), and which neighbouring screens did not change; a screenshot path alone is not enough.
