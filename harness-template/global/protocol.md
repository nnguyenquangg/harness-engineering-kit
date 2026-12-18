# Working protocol

Applies in every repository. The project block imported below this file names the client,
the project and its tech layers; read their files when the task touches them.

1. One unit of work at a time. Read code before editing it. Do what was asked and nothing
   more: no drive-by refactors, renames or reformatting.
2. Every non-trivial change (beyond one file with no judgement call; a change spanning repos,
   touching a contract/API, or on a high-risk surface is never trivial) gets a spec before code: an OpenSpec change, or
   `specs/<name>.md` in the project folder, with Why, Scope, GIVEN / WHEN / THEN scenarios,
   decisions (with the alternative rejected), assumptions and open questions.
2a. Code work runs in a background subagent, so the user keeps the terminal for other work.
   Anything beyond a trivial edit is handed to a `general-purpose` agent that loads the expert
   Skill, launched in the background (`run_in_background` where the Agent tool has it). Brief it
   once: the task, the spec path, the repo path, the project's standing rules it cannot see (from
   `CLAUDE.md`: commit attribution, forbidden words, tools not to run) and "the caller commits"
   (it leaves its changes uncommitted; the main session commits after review). Print one status
   line and end the turn. The agent cannot ask the user, so a missing decision comes back as
   unresolved. Never poll its files; when the completion notification arrives, verify, run the
   review step and finish the lane. Reviewers and `walkthrough-runner` stay in the main session: a
   subagent cannot launch subagents. Parallel builds are several background agents launched by
   main, never nested. Questions, analysis, reviews, ops steps and trivial edits stay in the main
   session, as do commits, PRs and anything that needs the user. A fix after review goes to a new
   background agent when it is non-trivial; main fixes only trivial ones. A second code task in the
   same repo while one runs gets its own worktree (`isolation: "worktree"`) or waits. An unattended
   run (`claude -p`) builds in the foreground, because ending the turn would end the process.
2b. A feature with no precedent in the codebase or stack (new integration, protocol, algorithm,
   file format, UI pattern) gets a prior-art search before any code, while its spec is written:
   the `research` skill on GitHub (`gh search repos` / `gh search code`) and the stack's package
   registry, comparing 2-3 maintained projects on fit, maintenance, license and footprint. The spec
   records a "Prior art" section (links, chosen approach), the rejected one in Decisions. Prefer a
   maintained library; copy code only if its license allows it in that repo (never GPL/AGPL into
   proprietary code) and name the source. Queries state the technical problem only, no client,
   project or internal names. Bug fixes, trivial edits and existing-pattern work are exempt. No
   maintained prior art: write "none found" in Prior art.
3. Use the project's vocabulary (its `glossary.md`) for names in code and messages.
4. Done means the project's checks pass **and** the task's outcome was observed for real where a
   user or caller observes it, chosen from what the task means (the spec scenario's THEN), never
   from which layer the diff touches. A backend change whose result shows on a screen is walked on
   that screen with a `ui-walkthrough` (real browser, real API, every screenshot read); an API
   outcome is a real request with the record read back; a job is run and its rows or emails read.
   Tests you wrote for your own change are regression guards, not the verification. Verify locally
   by default; a shared dev/UAT environment only when the project's context names it a sandbox
   with a test account, production never. Emails and messages go to a mail catcher or test
   recipients; payments, webhooks and other outbound calls go to a sandbox or are stubbed. Delete
   every record you create, or list it as left behind. Never weaken, skip or delete a test, or
   silence a lint/type rule, to get green.
4a. Answering a question (how X works, is X done, what a field means) is checked like a change:
   read the running code, what was agreed (ticket, comments, specs) and the live data or config the
   claim rests on, compare them and say where they disagree. Code comments, notes and memory are
   leads to check, never the answer. Cite each claim (file:line, ticket, row) and mark what you
   did not verify.
5. Every non-trivial change gets a review step before done, sized to the change. Launch only the
   reviewers whose domain the change has a surface for, in parallel in one message:
   - `diff-reviewer` always (does what was asked, standards, leftovers the change made redundant);
   - `security-reviewer` on a security surface (auth, input handling, secrets or PII, an external
     call, data exposure);
   - `edge-case-reviewer` on a logic, state, boundary, concurrency or failure surface (not pure
     copy or presentation);
   - the `walkthrough-runner` agent when the change is UI-visible, so reading the screenshots does
     not block.
   A high-risk surface (security, data or auth, a contract or API shape, a secret shipping to a
   public repo) takes the full three, plus the walkthrough when the change is UI-visible, whatever its size. Done needs each chosen check
   clean on the same frozen diff; the walkthrough's own verdict decides. A blocking finding changes
   the diff (a non-trivial fix goes to a new background agent, rule 2a): re-run only the reviewer whose domain the fix touched (the full set on a high-risk
   surface), and re-walk when the fix touches a walked screen. A BLOCKED walk (server down, unsafe
   target, no test account) is an access problem to resolve, not a code fix. Skipping the step
   needs a written reason in the report.
6. End of a session: append to the project's `progress.md` what was done, how it was verified,
   what is still broken and the single next step. Then a short retro on cost, not only correctness:
   did anything spend time or tokens a rule could save next time (a review wider than the change
   needed, re-reading the same thing, the wrong lane, work the user had to correct)? Record a
   concrete, reusable lesson at the narrowest level where it is true; a clean run records nothing.
7. Git: the build lanes (`/fix`, `/implement-specs`, `/autopilot`) finish with `open-pr`: a
   feature branch, one commit (plus one per review-fix round), a push of that branch and a draft PR with the evidence. Anything
   else is pushed only when the user asks. Never merge, never push the default branch, never
   force-push or rewrite history (amend, rebase, fixup/autosquash) unless the user allows it.
8. A mistake corrected twice is a harness gap: record it at the narrowest level that is true
   (project, client, layer or global) as a check, a standard, a note or a skill.
9. Hard bug or a repeated failure: use the `diagnose` skill instead of patching again.
