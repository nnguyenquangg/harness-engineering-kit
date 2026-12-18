---
name: task-analyzer
description: Front door for a raw task - size it up (essence, type, scale, tags), read whether the user's own words mean "just look" or "go do it", then either hand back the analysis or drive the matching lane itself (direct / fix / make-plan / autopilot / research). Different from /research (which investigates an external topic; this looks at the task itself). Triggers on "task-analyzer", "analyze this task", "how big is this", or any bare requirement with no other command named.
---

# task-analyzer: size the task, then do exactly as much as asked

You are often the first thing invoked on a new ask, before the user has decided which lane
fits. Two jobs, in this order: size the task, then do exactly as much as the words ask.

## 1. Intent, from the user's own words (decides everything after)
- **Look-only** wording ("look into", "analyze", "what would it take", "how big", "compare"):
  steps 2–4, print the analysis, stop. Reading only: no edits, no long-running checks, no
  memory writes. If the ask is really about an external topic rather than the work, point to
  `/research`.
- **Do** wording ("do it", "fix", "implement", "build", "ship it"): steps 2–5, no further
  check-in.
- **A question or pushback** ("what does X mean?", "why did…", "what are you doing?", often with a
  screenshot taken while the user is testing): this is understanding, not a change. Answer it in a
  few lines from the code, what was agreed and the live data, citing each claim, then stop: no lane,
  no spec, no edit, no reviewer. When the pushback is about something you are doing, stop doing it
  first and say so.
- **Not a code change** (a report, a release note, a timesheet, a question about a past run): no
  lane and no code reading; use the matching skill if one is installed, or answer directly.
- **Neither** (a bare description of a problem or a want): treat it as do-wording. The user
  invoked this skill to hand the task over, so never ask "analyze or proceed?". Questions about
  the requirement itself belong to `grill-me`; a decision only the user can make still goes to
  the `make-plan` lane, which stops for review.
- **A spec is always written** for anything beyond trivial, whatever the wording: an OpenSpec
  change (proposal + delta specs with GIVEN / WHEN / THEN scenarios) is the audit trail of what
  was asked and what was decided. With do-wording the spec is written and the build continues;
  when the user asked for specs first, it is written and stops for review; with look-only
  wording nothing is written, the analysis only names the spec that would be. No
  `openspec/` in the project yet: run `openspec init --tools claude` first (it only adds the
  `openspec/` folder); if the user does not want OpenSpec there, write the same sections
  (why, scope, GIVEN / WHEN / THEN scenarios, decisions) into the PR description instead.

## 2. Orient
- `openspec list --json`: a change already in flight for this goal means the task is a
  continuation; resume it (`/implement-specs`) instead of starting over.
- Read the project's `CLAUDE.md` (root + any nested one where the work lands) and project
  memory for anything relevant: vocabulary, conventions, gotchas, architecture decisions.
- Locate the code the task touches (`Grep` / `Glob` / the `Explore` agent): the scale is
  counted, not guessed.
- Do-mode only: run the project's fast checks (lint / unit tests as the project defines them).
  Red before you touched anything makes "baseline green" the first unit of work.

## 3. Size
- **Essence**: the fundamental purpose behind the wording. "broken / throwing / not working"
  is a fix (a defined wrong behaviour); "add / implement / build" is an implementation;
  "refactor / clean up / extract" is behaviour-preserving; "why / how does X work" is
  understanding, not yet a change; an architecture choice is design.
- **Type**: fix | implementation | refactoring | design | quality | understanding.
- **Scale** by files actually touched: trivial: at most one file and no judgement call; small: 1–2
  files, one function or component, with a judgement call or a test to write; medium 3–5 with some open decisions; large 6+, cross-cutting, or
  touching a contract, schema or public API. A change that spans more than one repo, or touches
  a contract or API shape, is never trivial or small, and a high-risk surface (step 5) is never trivial.
- **Unfamiliar**: flag it when the feature has no precedent in the codebase or the stack (a new
  integration, protocol, algorithm, file format, UI pattern). Its spec step then runs the
  prior-art search first (`research`, protocol rule 2b) and records a "Prior art" section. Not for
  fixes, trivial edits or work that follows an existing pattern.
- **Tags & experts**: tags from the request and the touched code's stack (file types,
  framework, layer). Pick a primary expert skill + 0–2 supporting from the skills actually
  installed here, one line of reasoning each; never name one that is not present.

## 4. Lane
| Situation | Lane |
|---|---|
| Trivial | **direct**: edit, run the project's checks, observe the outcome where a user or caller sees it |
| Small or medium defect, no design decision | **`fix`**: `diagnose` for the cause, failing test first, smallest change, observe the outcome where the user saw the bug, the sized review step when non-trivial |
| Medium or large change whose open decisions have conservative defaults, or the user said "busy", "do it all" | **`autopilot`**: specs + AI review gate + build, assumptions logged |
| A decision only the user can make (irreversible, business rule, large blast radius), or the user asked for a plan/spec first | **`make-plan`**: specs + ADRs, stop for review |
| The ask is itself unscoped (an idea, not yet a task) | **`research`** first, then re-run this analysis on its recommendation |

Two lanes plausible: take the more cautious one and say why in one line.

Print exactly this block (look-only stops here):
```
## Task analysis
Essence: <one line>
Type: <fix|implementation|refactoring|design|quality|understanding>
Scale: <trivial|small|medium|large> (~N files: <paths>)
Repos / contracts touched: <one repo, none | list>
In-flight change: <none | openspec change name>
Lane: <direct|fix|make-plan|autopilot|research> — <why, one line>
Verify: <where the outcome is observed, from what the task means: screen walkthrough | API read-back | job/email output> — <why, one line>
Reviewers: <diff only | diff + security and/or edge-case | full three (+walkthrough when UI-visible)> — <the surfaces it touches>
Spec: <trivial, none | will be written: openspec/changes/<name> | exists: <name>> (+ prior art first when unfamiliar)
Expert(s): <primary> (+ <supporting>) — <why, one line>
```

## 5. Act (do-mode)
- **Review comment** (the task is a reviewer's note on an open PR/MR): before editing, trace
  what the requested change makes redundant across every repo it touches: a value that becomes
  constant, a branch that can no longer run, a field nobody reads. Remove those end to end in
  the same round (contract, producer, every consumer, docs, tests) and say so in the reply,
  rather than applying the words literally and waiting for the next comment.
- **Code goes to a background agent** (protocol rule 2a). Beyond a trivial edit, in the `fix` and
  `autopilot` lanes (and `implement-specs`), main sizes the task, does the research and writes the spec when the lane
  needs one. It then launches a `general-purpose` agent in the background (`run_in_background`
  where the Agent tool has it) that loads the expert Skill and does the lane's build steps, prints
  one status line and ends its turn. In `autopilot` and `implement-specs`, spec-loop does this per
  implement pass.
  - The brief is all the agent knows: the task, the spec path, the repo path, the lane's build
    steps, the project's standing rules from `CLAUDE.md` (commit attribution, forbidden words,
    tools not to run) and "the caller commits: leave the changes uncommitted". It returns files
    changed, test output, the observed outcome (for UI work the walk folder and `walk.mjs` path)
    and anything unresolved. It cannot ask the user, so a missing decision comes back as
    unresolved.
  - Never poll its files. On the completion notification main reads the report, re-runs the
    project's checks and finishes the lane. Review (reviewers, `walkthrough-runner`), `open-pr` and
    commits stay in main, because a subagent cannot launch subagents.
  - The `direct` lane, `make-plan` and `research` stay in main; an unattended run (`claude -p`)
    builds in the foreground. A second code task in the same repo while one runs gets its own
    worktree (`isolation: "worktree"`) or waits.
- **Follow the lane's own SKILL.md end to end** (`fix`, `autopilot`, `make-plan`, `research`)
  as if the user had invoked it, passing this analysis so it is not redone. That lane's
  guardrails apply in full: `make-plan` still stops for review with no production code.
- **Review step, sized to the change**: anything beyond trivial, review-fix rounds included, gets
  a review step. Launch only the reviewers whose domain the change has a surface for, in parallel
  in one message: `diff-reviewer` always (task/spec, project rules, leftovers);
  `security-reviewer` on a security surface (auth, input, secrets/PII, external calls, data
  exposure); `edge-case-reviewer` on a logic, state, boundary, concurrency or failure surface (not
  pure copy or presentation); the `walkthrough-runner` agent when the change is UI-visible (the
  implementer has prepared the servers, data and `walk.mjs`), so reading the screenshots does not
  block. A high-risk surface (security, data or auth, a contract or API shape, a secret shipping to
  a public repo) takes the full three, plus the walkthrough when the change is UI-visible, whatever its size: a one-line auth change is
  not small. Give each the task, the base branch, every repo path and the OpenSpec change name.
  Done needs each chosen check clean on the same frozen diff, the walkthrough's own verdict
  deciding. A blocking finding re-runs only the reviewer whose domain the fix touched (the full set
  on a high-risk surface) and re-walks a changed screen; a BLOCKED walk is an access problem, not a
  code fix. Name the set in the `Reviewers:` line; skipping needs a written reason in the report.
- **Done** means the project's checks pass and the task's outcome was observed where a user or
  caller observes it (the `Verify:` line), chosen from what the task means, never from which layer
  the diff touches: a backend change whose result shows on a screen is walked on that screen; an
  API outcome is a real request with the record read back; a job is run and its output read. Your
  own tests are regression guards, not the verification. A trivial UI-visible change (the `direct`
  lane, no review step) is walked inline with the `ui-walkthrough` skill.

## Guardrails
- One command, adaptive depth: the user should not have to know in advance whether this is a
  `/fix`-sized or `/autopilot`-sized ask.
- Never ask whether to analyze or proceed; read it from the words.
- Never invent an unavailable expert skill.
- Look-only means no code, no long-running checks, no memory writes.
