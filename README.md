# harness-engineering-kit

Claude Code skills, commands and subagents that take a task from plain language to a reviewed,
verified draft PR. Built on [OpenSpec](https://github.com/Fission-AI/OpenSpec).

This is the public part of my **harness engineering** setup: the workflow, the rules and the
reviewers, with nothing tied to one machine or one client. A private personal harness runs on
top of it (per-project context, hooks, scheduled loops) and is not shared.

## Commands

| Command | For | Does |
|---|---|---|
| `/task-analyzer <task>` | any task | sizes it, then runs the right lane below (or just reports, if you only asked) |
| `/fix <bug>` | a bug | root cause → failing test → minimal fix → verify → reviewers → draft PR |
| `/make-plan <goal>` | a feature | specs + ADRs, then **stops for your review** |
| `/implement-specs` | approved specs | builds until the code matches the specs → verify → reviewers → draft PR |
| `/autopilot <goal>` | "do it all" | plan + build in one run, an AI gate instead of yours, assumptions logged → draft PR |
| `/research <target>` | an idea | web + codebase brief: options, wireframe, flow |
| `/what-now` | lost | where you are and what to run next |

## How it works

Going down the left, each step decides something. Going up the right, each step proves one of those
decisions. The dashed lines show which check answers which decision.

![V diagram. Left side, going down: task, size it, spec, approve the spec, expected results. Bottom: build. Right side, going up: run the tests, use it for real, review, draft PR. Anything wrong on the way up goes back to the build.](docs/harness-v.png)

| Step | What happens | What it leaves behind |
|---|---|---|
| 1. Task | You describe the bug, feature or idea in your own words. `/make-plan` asks you questions first when it is unclear | |
| 2. Size it | Counts the files it touches, looks at the risk, picks the expert skills. `/task-analyzer` also picks the command to run | From `/task-analyzer`, a short task analysis |
| 3. Spec | Writes GIVEN / WHEN / THEN scenarios, the tasks, and the decisions behind them; looks for prior art first when the feature is unfamiliar | `openspec/changes/<name>/` |
| Approve | `/make-plan` stops here for you. `/autopilot` has an independent agent review the spec instead, and logs its assumptions | An approved spec |
| 4. Expected results | Each THEN gives the values the tests must expect, so the code is never used to check itself | |
| 5. Build | Makes the smallest change with its tests, then removes code it made dead. A bug starts with a test that fails | The diff |
| 6. Run the tests | End-to-end, then unit | Test output |
| 7. Use it for real | Calls the API, or clicks through the UI with Playwright like a user; every UI write is read back over the API and every screenshot is read | For UI changes, `verify-screenshots/<date>-<task>/<slice>/` with `review.md`, kept out of git |
| 8. Review | A fresh agent checks the code against the spec. Then lint, build and the full suite run. Then the reviewers run in parallel: `diff-reviewer` always, security and edge-case when the change needs them, all three on a high-risk change, and `walkthrough-runner` when the UI changed | Verdicts |
| 9. Draft PR | Opens a PR from a feature branch with the spec, the checks, the screenshots table and the verdicts. `/implement-specs` and `/autopilot` also archive the spec and note what was learnt in the project memory | The PR; the spec in `openspec/specs/` |

On a private repo, `open-pr` also pushes the screenshots, minus any that show a secret or personal
data, to a separate `pr-evidence` branch. On a public repo it does so only if the project's `CLAUDE.md` allows it.

High-risk means security, data or auth, a contract or API shape, or a secret shipping to a public
repo, whatever the size of the change.

When a check fails, the work goes back to step 5 and comes up again. A fix re-runs only the
reviewer whose area it touched, or all three on a high-risk change. If the same failure comes back
a third time, `diagnose` looks for the cause instead of another patch.

## How to follow it

Not sure which command? Use `/task-analyzer <task>`; it picks one for you.

| Command | Steps it covers | Where you come in |
|---|---|---|
| `/make-plan`, then `/implement-specs` | 1 to approve, then 4 to 9 | You answer questions if the task is unclear, approve the spec, and review the PR |
| `/autopilot` | 1 to 9 | You check the logged assumptions and review the PR |
| `/fix` | Finds the cause first, then 4 to 9. The spec is short, and only for a fix that is not trivial; step 8 goes straight to the reviewers, and a trivial fix skips it | You review the PR |

Any of them also comes back to you when it is stuck: a gap in the spec, a login it has no test
account for, or a review that still fails after several rounds.

For example, a feature where you want to see the plan first:

```text
/make-plan add CSV export to the orders page
    read openspec/changes/<name>/ (proposal, decisions, specs, tasks)
    ask for changes until you agree
/implement-specs
    keep working; the build runs in the background
    review the draft PR, then merge it yourself
```

Lost halfway? `/what-now` shows where you are and what to run next.

You review and merge the PR. Nothing is ever merged, pushed to the default branch or
force-pushed for you.

## Rules every lane follows

- A spec before code for anything beyond a one-file, no-judgement edit.
- Code work beyond a trivial edit runs in a background subagent: the main session sizes the task,
  writes the spec, hands the build to a `general-purpose` agent, prints one status line and ends
  its turn, so you keep the terminal. Reviewers, the walkthrough and the PR stay in the main
  session (a subagent cannot launch subagents); when the agent reports back, the main session
  verifies, runs the review step and opens the PR.
- Done means the outcome was observed where a user or caller sees it (the screen, the API
  response read back, the job's output), chosen from what the task means, not from which layer
  the code is in. Your own unit tests are a guard, not the proof.
- Never weaken, skip or delete a test to get green; expected values come from the spec.
- A change that makes a flag constant or a branch dead removes it end to end.
- The same failure three times → `diagnose` instead of another patch.

## Harness structure

The rules above are generic. What makes an agent good on *your* projects is context: the
project's vocabulary, its commands, the gotchas of its stack, the client's conventions. A harness
keeps that context outside the code repos, in layers that Claude Code loads through `@imports`:

```text
my-harness/
├── global/                 protocol.md (how to work) · standards.md (what reviewers check)
├── layers/<tech>/          standards.md · notes.md        e.g. nestjs, postgres, react
└── clients/<client>/       standards.md · notes.md        their conventions, environments
    └── projects/<project>/ context.md · glossary.md · standards.md · progress.md
                            decisions/ · specs/ · index.md (what a session in the repo loads)
```

`scripts/harness-scaffold.sh` creates it from `harness-template/`. It never overwrites a file and
never commits anything into your project repos:

```bash
scripts/harness-scaffold.sh init    ~/my-harness                    # global protocol + standards
scripts/harness-scaffold.sh global  ~/my-harness                    # ~/.claude/CLAUDE.md imports it
scripts/harness-scaffold.sh project ~/my-harness acme/shop nestjs postgres
scripts/harness-scaffold.sh link    ~/my-harness acme/shop ~/code/shop
```

`link` writes a `CLAUDE.local.md` into the repo that imports the project's `index.md`. The file
is git-ignored through `.git/info/exclude`, so the client's `.gitignore` stays untouched. Claude
Code asks once to allow the external import. Keep the harness folder private and writable only
by you: whatever is in it is read as instructions in every session. The imports hold absolute paths: after moving the harness folder, re-run `global` and `link`
and delete the old lines. Fill in `context.md` and `glossary.md` first. After
that, every repeated mistake becomes a line at the narrowest level where it is true.

## What's inside

- `skills/` — the commands above, plus `spec-loop`, `ui-walkthrough` (with a Playwright
  template), `open-pr` and `diagnose`.
- `agents/` — `diff-reviewer`, `security-reviewer`, `edge-case-reviewer` (read-only), and `walkthrough-runner` (runs the UI walkthrough in parallel with them). The reviewers run on `model: sonnet` and `walkthrough-runner` on `model: opus`; if your plan lacks Opus, change the `model:` line in its frontmatter.
- `harness-template/` + `scripts/harness-scaffold.sh` — the empty harness above.
- `commands/` — slash-command wrappers. `docs/CLAUDE-snippet.md` — paste into a project's
  `CLAUDE.md` to make this the default workflow.
- `docs/harness-v.drawio` — the diagram above. Edit it in [draw.io](https://www.drawio.com), then
  export it again with the desktop app's command line: `drawio -x -f png -s 2 -b 20 -o docs/harness-v.png docs/harness-v.drawio`.

## Install

```bash
git clone git@github.com:nnguyenquangg/harness-engineering-kit.git
cd harness-engineering-kit && ./install.sh   # symlinks into ~/.claude
```

`--copy` copies instead of linking. `--force` replaces a same-named skill or agent that you
installed from elsewhere; by default those are skipped. Use `--force` once to upgrade an old
`--copy` install. The script also installs the OpenSpec CLI, the `grill-me` skill and two
optional plugin packs of stack experts. Restart Claude Code afterwards.

`security-reviewer` follows Trail of Bits' `differential-review` skill when it finds it in
`~/.claude/skills/` (never a copy inside the repo under review); install it from
[trailofbits/skills](https://github.com/trailofbits/skills) (pin a commit you have read). Without it
the reviewer falls back to a built-in checklist and says so.

Per project, run `openspec init --tools claude`. For UI checks, install Playwright in that project
(`npm i -D playwright @playwright/test`). For draft PRs, the GitHub CLI must be logged in
(`gh auth login`).

MIT licensed. Dependencies keep their own licenses.
