---
name: pipeline
description: Runs a fix or feature request through three independent subagents — a planner, a builder and a tester — automatically, looping test failures back through the planner until the change passes. Use this whenever the user describes a bug fix, change, addition or feature they want made to an app or codebase and wants it implemented end to end, including phrasings like "fix X", "add Y", "make it so that...", "/pipeline ...", or "run the pipeline on this". Prefer this over implementing directly when the change touches real application code.
---

# Plan → Build → Test pipeline

The user gives you one change request. You are the **orchestrator**: you don't plan, write code or test yourself. You set up a run, launch three role subagents in order, pass files between them, and report the result. Run the whole thing without stopping to ask the user unless something listed under "Stop and ask" happens.

Why this shape: each role gets a fresh context holding only what it needs, so the builder isn't distracted by exploration and the tester judges the code against the plan instead of trusting the builder's account of it. Handing off through files (not pasted conversation) keeps every subagent prompt short, which is where most of the speed comes from.

## 1. Set up the run (keep this quick)

1. Find the repo root (`git rev-parse --show-toplevel`, or the current directory).
2. Make a slug from the request (e.g. `fix-login-redirect`) and create `.pipeline/runs/<slug>/`. Write the user's request verbatim to `request.md`.
3. **Project profile.** If `.pipeline/project.md` exists, use it. If it doesn't, write it once: language/framework, how to install, how to run the tests, how to lint/typecheck, and where the tests live. Find these from CLAUDE.md, README, package.json / pyproject / Makefile etc. Every future run reuses this file, so nobody has to rediscover the test command. If you can't find any way to run tests, write that down. The tester will then rely on targeted checks, and the final report must say so.
4. If this is a git repo, create and switch to a branch `pipeline/<slug>`. If the working tree has uncommitted changes, don't switch branches; stay where you are and mention it in the final report. Never commit, push or merge; the user reviews the changes.
5. Make sure `.pipeline/` is listed in `.gitignore` (add it if missing).

## 2. Run the roles

Launch each role with the Agent tool (general-purpose subagent). Build each prompt from the matching file in `references/`, filling in the paths. Pass **paths**, not file contents: subagents read the files themselves.

| Step | Role | Reads | Writes |
|---|---|---|---|
| A | Planner (`references/planner.md`) | request.md, project.md, codebase | plan.md |
| B | Builder (`references/builder.md`) | plan.md, project.md | code changes, build-notes.md |
| C | Tester (`references/tester.md`) | request.md, plan.md, project.md, `git diff` | test-report.md |

Run A → B → C in sequence. Each step depends on the one before it.

After C, read only the first line of `test-report.md`; it's `RESULT: PASS` or `RESULT: FAIL`.

## 3. The fix loop

On `RESULT: FAIL`:

1. Rename the report to `test-report-<n>.md` (n = cycle number) so nothing is overwritten.
2. Launch the **planner** again in revision mode, giving it `test-report-<n>.md` and the current `plan.md`. It decides what to change and appends a `## Revision <n>` section to plan.md. It may decide a failure is a bad test rather than bad code, and can say so.
3. Launch the **builder** with the revision section to apply.
4. Launch a **fresh tester**: a new subagent, not a continuation, so it stays independent.

Allow up to **3 fix cycles**. If it's still failing after that, stop. Repeated failure usually means the plan or the request needs a human decision, and more cycles mostly burn time.

## 4. Stop and ask (the only interruptions)

Stop the pipeline and ask the user only when:
- the planner reports the request is ambiguous in a way that changes what gets built (it writes `BLOCKED:` at the top of plan.md with the question)
- a role would need to delete data, run a migration against a non-local database, change secrets or credentials, or touch anything outside the repo
- the 3-cycle limit is reached

## 5. Report back

Keep it short:
- **Result**: passed / failed after N cycles / blocked
- **What changed**: files touched, one line each (from build-notes.md)
- **Tests**: what ran and the outcome; any new tests added
- **Watch out for**: deviations from the plan, untested areas, anything the tester flagged as risky
- **Where**: branch name and `.pipeline/runs/<slug>/` for the full plan and reports
