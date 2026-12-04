---
name: ship
description: Plan and implement a task from an approved plan, with a plan review, a per-branch Gemini 4 Neon code review through the `code-review` skill, browser verification, and a bot-review fix loop after push. Use only when the user explicitly requests the ship skill.
---

# Ship

Invoke as:

```text
/ship <task or approved plan>
```

The plan gets one independent review unless the user asks to skip it.

Each PR in the plan's `## PR split` section is one branch. Every branch gets a Gemini 4 Neon code review before the push, and the repository's PR bots review after it. The main agent owns planning, decisions, finding verification, synthesis, and final validation. One BB child thread in the stack environment is the only implementation writer for a stack.

## Tools

- **Branch:** `git switch -c <branch>`
- **App setup:** the repository's documented commands.

## Models

Every spawned child uses `bb thread spawn --project "$BB_PROJECT_ID" --parent-self --permission-mode full` with its environment flag and the role's flags below:

- **Plan reviewer:** `--provider pi --model google-vertex/gemini-4-neon --reasoning-level high`
- **Writer:** `--provider pi --model google-vertex/gemini-4-neon --reasoning-level high`
- **Code reviewer:** `--provider pi --model google-vertex/gemini-4-neon --reasoning-level high`
- **Browser verifier:** `--provider pi --model google-vertex/gemini-4-neon --reasoning-level medium`
- **Write-path rehearsal:** `--provider pi --model google-vertex/gemini-4-neon --reasoning-level high`

## Progress check-in

When a root thread (one with an Answer pane) delegates `/ship` or spawns long-running implementation or verification children, schedule a 5- or 10-minute recurring BB automation targeting the root thread so it checks active children without blocking chat:

```bash
bb automation create --project "$BB_PROJECT_ID" --name "<slug> check-in" --cron "*/10 * * * *" --timezone UTC --target-thread "$BB_THREAD_ID" --provider <provider> --model <model> --prompt "Check active /ship children and update the Answer pane's Running section; keep Answer unchanged unless a child is blocked or stalled."
```

Delete the automation (`bb automation delete <id> --project "$BB_PROJECT_ID" --yes`) as soon as the work finishes or stops at a user gate.

## Plan

The **spec** is the acceptance criteria, and the plan maps every item in it. Choose one of three entry paths:

1. **Existing agreed artifact:** reuse an approved Linear doc, local Markdown doc, HTML plan, or Figma plus short delta note as-is. Never rewrite an agreed document into a second format just for `/ship`.
2. **Small, clear task settled in chat:** skip the spec file and map the agreed requirements directly as `REQ-1`, `REQ-2`, … in `plan.md`.
3. **New spec needed:** write one concise, free-form spec at `~/code/scratch/<slug>/spec.md` using the `plain-words` skill (including its read-only adversarial review focused on accuracy, readability, and conciseness—never defensive bloat) and get it agreed first:
   - Pick the structure that fits the work (short end-to-end flow, compact schema tables and example JSON shapes, input/output examples, permissions matrix, or decision list) with numbered sections (`§1`, `§2`, …) so `plan.md` can map every item.
   - Cover product and behavioral outcomes, concrete schemas or contracts, and **only** key technical decisions that have real alternatives or are hard to change later (storage shape, deploy or migration order, runtime ownership, concurrency or failure semantics). Leave obvious plumbing and single-obvious-answer details to `plan.md`.
   - Verify every factual claim about current code or behavior directly against the codebase before presenting.
   - Put verified codebase or CI wiring traps for `/ship` in a short, clearly labeled skippable footer section instead of mixing them into human decisions.

Use an existing approved plan without recreating or reopening it. Otherwise inspect the task and the code, then write `plan.md` with the `write-plan` skill. Under `/ship`, the `write-plan` approval pause happens after the adversarial plan review, not before it: move straight from writing `plan.md` to the plan review unless the user asked to skip the plan review.

Unless the user asked to skip the plan review, spawn one fresh read-only reviewer child with `--environment "$BB_ENVIRONMENT_ID"` and the **Plan reviewer** flags from `## Models`. The brief names the plan path and the report path `.reviews/plans/<slug>/<slug>-review.md`, and contains these terms, verbatim:

```text
You are a read-only plan reviewer. Read the plan, the spec it names (if any), and the code it touches. Do not edit files, run builds or tests, or create files other than the report. Do not read .reviews/ or earlier review rounds. Review at two levels. Strategy: is this the right approach? Name every bad decision: a wrong design, a missing or unneeded piece, a simpler approach the existing code supports, a change from main that the spec does not ask for, or a PR split that will be hard to ship. Validity: find where the plan is wrong about the code, where a spec item or requirement is not delivered by the steps mapped to it or is narrowed outside "Out of scope", and where the plan would break an existing behaviour. Do not propose defensive mechanisms (retries, locks, fallbacks, and similar) unless you cite an observed failure. Write the report with these headings, in order: ## Verdict (pass or changes requested), ## Findings (each with file evidence), ## Open questions. Your final message is the report path.
```

Return control after spawning; BB reports the child's completion. When the report lands, verify each finding against the code and revise `plan.md` directly for the findings that hold. You own the plan, so the plan is the record; do not write a synthesis file. The review is complete when the report has a valid verdict and its required revisions are resolved; a missing or unparseable report is rerun once with a fresh child. There is no second round by default.

Accept a finding only after you verify it against the code. A finding that proposes a retry, fallback, lock, fence, checkpoint, resume path, sweep, timeout, validation layer, or compatibility path is rejected or deferred unless it cites an observed failure, a measured requirement, or a user requirement. Reviewers are adversarial by design; your verification is the filter. This rule also governs the bot-review synthesis below.

After the plan review is complete (or right after writing `plan.md` when the user asked to skip the plan review), post the plan's `## PR split`, `## Out of scope`, and `## Open questions` sections verbatim. When the plan was reviewed, include one short summary: accepted findings by number, and each rejected finding with its reason. Wait for the user's approval before implementation, unless the user said at the start to skip this approval. An open question that names a spec item or requirement blocks approval until the user answers it. If the user asks for another review round, run it the same way with a fresh child and a `-v2` report, revise `plan.md` for the findings that hold, post the short summary and any changed `## PR split`, `## Out of scope`, `## Open questions`, or `## Acceptance criteria mapping` sections, and wait for approval again.

## Implement

Require a clean worktree and record the pre-implementation Git SHA after the plan is settled.

The stack environment is this thread's environment when it is a BB worktree; otherwise it is a new BB worktree that the writer creates. Spawn the writer with `<stack environment flag>` and the **Writer** flags from `## Models`. `<stack environment flag>` is `--environment "$BB_ENVIRONMENT_ID"` or `--new-environment worktree`. The writer brief contains the absolute plan path, the branch name prefix, and these standing terms, verbatim, with `<branch command>` replaced by the Branch command from Tools:

```text
Scope: build what the plan's steps and the spec items or requirements they map to need, including work no step names (a config entry, a caller), and nothing else. The plan's "Out of scope" section is binding. Do not add defensive mechanisms (a lock, revision fence, retry, sweep, fallback, cache) that no spec item or requirement needs. If an item cannot be met as planned, or meeting it needs a decision the plan and spec do not settle, stop and ask. Same rule for every fix round.
Tests: add no unit tests, except tests that prove a database migration's SQL. Check each branch with type checks, lint, and the plan's Verify lines; the existing test suites run once, in the final test pass.
Local state: never run destructive local commands (database reset, seed, data deletion) unless the validation section names them.
Setup failures: at the first setup failure (a service, build, migration, login, port, or rate limit that does not work, or a page that does not load), stop and report the command and its exact error. Do not retry, reload, wait it out, or work around it.
Git: one branch per PR in the plan's "PR split" section, in merge order. Create each with `<branch command>` on top of the previous branch, commit that PR's steps there, and run each step's "Verify" line and the plan's "Test & verification plan" commands that apply before you start the next branch. No push, no PR.
```

Return control after spawning. BB reports the child's blockers and completion to this thread; do not poll or wait. Continue the same child with `bb thread tell <id> "..." --reasoning-level <writer reasoning level> --mode auto` (using the **Writer** reasoning level from `## Models`) until every step and its verification are complete. One writer builds the whole stack: each fix low in the stack restacks everything above it, so two writers would rebase over each other. Start a fresh writer for a new stack, or when the current one has accumulated its own design ideas; context is not worth drift.

### Code review

When the writer reports the build complete, review every branch before browser verification or push. Spawn one read-only reviewer per branch, in parallel, with `--environment <stack environment ID>` and the **Code reviewer** flags from `## Models`. The brief is short: read the `code-review` skill; review branch B against parent P, the plan at its absolute path, and the spec at <location>; write the report to `.reviews/code/<slug>/<branch>-v<N>.md`. From round 2 on, the brief also carries the previous round's findings, each marked accepted with its fix commit or rejected with the reason.

Return control. When the reports land, verify each finding against the code and apply the `decide` skill: fix what falls inside the plan and spec by sending the writer one fix round, grouped by branch, bottom of the stack first; raise a finding that needs a preference the plan and spec did not settle. A round is clean when it confirms zero P0 and zero P1; accepted P2 and P3 findings ride along in a fix round that happens anyway and are otherwise left to the PR bots. After a fix round, rerun the reviewer with a fresh child on every branch the round changed. Stop at a clean round, or after three rounds, when the open P0 and P1 findings go to the user.

### Final test pass

After the code review is clean, have the writer run the `final-test-pass` skill on the top branch. An unexpected failure stops for the user. Intended and structural test edits are commits on the branches that caused them; rerun the code review only on a branch whose product code changed.

### Browser verification

Skip this when the plan's "Test & verification plan" names no browser flows; its commands are the verification. Otherwise, after the code review:

0. Make sure the task has a Linear ticket. When it has none, create one in the plan's Linear project and team, and put its closing reference in the PR bodies.

1. Have the writer bring the app up with the repository's own setup, service, seed, and health commands, as listed under App setup in Tools. Run each service in its own BB terminal, `bb terminal create --environment <stack environment ID> --title <service> --command "<command> 2>&1 | tee ~/code/scratch/<slug>/logs/<service>.log"`, so it persists and shows in the BB UI. Keep logs outside the worktree: a dev server that watches the worktree rebuilds on each log write and reloads the page in a loop. Every service runs the stack's code, and every setting that points to another service (URLs, ports) points to the stack's copy of it, not to another checkout's. It reuses a healthy running service. At the first setup failure it stops and reports the command and its exact error, with no retry; you take it to the user.
2. Have the writer write `.reviews/verify/<slug>/readiness.md` with these headings, each filled:
   - **Flows**: the browser flows from the plan's "Test & verification plan": entry URL, steps, expected UI result, and tables written per flow.
   - **Services**: URL and port per service, and the health check that passed for each.
   - **Login**: the dev or test login path and credentials source, or "none needed".
   - **Logs**: the teed log file paths.
   - **Database**: how to open a query shell and the tables the flows write.
   - **Previous round** (round 2 and later): the last verdict's issues, now claimed fixed.
3. Have the writer run a smoke check before every round:
   - Confirm no running dev server writes its log inside the worktree (for example under `.reviews/` or `.sand/`).
   - Open every flow's unique entry URL in tabs of one browser session (on round 2 and later, open only URLs whose flow changed, unless a dev server restarted or its config changed). Confirm each tab renders non-empty content at the expected URL and produces a request line in this stack's service log.
   - Set `window.__smoke = 1` on each open tab, record each dev-server log's line count, and wait one shared 5-second window. Confirm every tab still has `window.__smoke === 1` and the same URL, with zero new `Compiled`, `Fast Refresh`, or repeated document `GET` lines in the dev-server log. Close the browser (`agent-browser close --all`).
   - A failed smoke check stops the round: the writer reports the exact error with no retry, and you take it to the user.
4. Record a fingerprint: `git status --porcelain` and `git diff HEAD | shasum -a 256`.
5. Spawn the verifier with `--environment <stack environment ID>` and the **Browser verifier** flags from `## Models`. Always pass `artifact` mode explicitly in the brief, because `browser-verify` defaults to `video` mode. The brief is two lines: read the `browser-verify` skill, verify `.reviews/verify/<slug>/readiness.md` in `artifact` mode (round `R<N>`, cumulative `.reviews/verify/<slug>/evidence.json`), build `.reviews/verify/<slug>/embed/report.html`, and write the verdict to `.reviews/verify/<slug>/round-<N>.md`; at the first setup failure, stop and report the command and its exact error, with no retry. Return control.
6. When the verifier sends an interim message that it is waiting on its checker thread, return control and wait for its final verdict. On completion, recompute the fingerprint. A changed worktree voids the verdict: discard it and rerun the round. A missing round file, a missing `.reviews/verify/<slug>/embed/report.html`, an unparseable verdict, or a PASS with an empty walkthrough is unverified, never a pass; rerun the round once, then treat it as FAIL with the verifier's output as the issue.
7. FAIL: send the issues to the writer as a fix round, then start the next round from step 2. Three rounds is the cap; past it, report the open issues as unverified and stop for the user.
8. PASS. After any later change, walk again every flow that the change could affect on a new round (`R<N>`), keeping untouched passing flows in `.reviews/verify/<slug>/evidence.json`; the readiness file records that choice for each flow, with one line of reason.
9. Final HTML report, required before push: attach the latest passing `.reviews/verify/<slug>/embed/report.html` to the Linear ticket yourself and remove older HTML report attachments, so the ticket holds one current report; files on a remote machine are deleted with it. The round files' walkthroughs go into the PR body as verification evidence, and the PR body links the Linear ticket for the annotated HTML report, since Linear file URLs expire. Your report to the user links the ticket, never a file path.

### Write-path rehearsal

Run this after the code review whenever the change affects a write path, as the `write-path-rehearsal` skill defines it, whether or not browser verification runs. Spawn one child with `--environment <stack environment ID>` and the **Write-path rehearsal** flags from `## Models`; the brief is one line: read the `write-path-rehearsal` skill, rehearse the stack at `~/code/scratch/<slug>/plan.md`, and write the report. A blocking finding goes to the writer as a fix round, then the rehearsal reruns its failed cases; three rounds is the cap.

## Push

Push only on the user's word. Before pushing, identify whether the result is one PR or a stack. For each branch, bottom first, run `git push -u origin <branch>`, then `gh pr create --base <parent branch> --fill`. Submit ready for review, never draft; the bots skip drafts. Record every PR whose head was created or changed, in bottom-to-top order.

After pushing, use the repository's CI and preview wait scripts and documented stop rules when available; wait for the matching preview before browser verification against it.

## Bot review loop

Report every PR link. Then run the `pr-review-loop` skill on the PR set recorded at push. Send the writer the synthesis of accepted findings, never the raw review. The writer's scope terms apply to fix rounds.

## Stop boundaries

Stop for the user when a material product, scope, architecture, security, privacy, data-loss, or irreversible decision cannot be safely inferred, and at every point named above: plan approval, an unexpected failure in the final test pass, push, and findings raised under the `decide` skill.

For a stack, the push checkpoint must name every branch or PR that the stack submit will create or update. If that set changes, stop for renewed push approval.

The invocation does not authorize deployment, publishing, external communication, production changes, or spending outside the plan review and the requested fix cycles.

## Complete

Inspect the final diff and validation. Report the result, whether the plan was reviewed, the code review reports per branch, the fix cycles run and their synthesis files, the final test pass table, deferred findings, and residual risks.
