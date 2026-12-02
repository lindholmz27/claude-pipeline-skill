# claude-pipeline-skill: a plan → build → test skill for Claude Code

A Claude Code skill that takes a single change request, like `/pipeline fix the login redirect loop`, and carries it through three independent AI agents (a **planner**, a **builder** and a **tester**) with no hand-holding in between. Test failures go back through the planner, which decides how to fix them, until the change passes or a retry limit is reached.

## Why

When one AI session explores the codebase, writes the code and checks its own work, a few things go wrong:

- its context fills up with exploration, so it gets slower and loses focus by the time it's writing code
- it grades its own homework, so it tends to accept its own assumptions
- when something fails, it patches the symptom instead of revisiting the plan

Splitting the work into separate roles fixes each of these. Doing that by hand means setting up three agents for every change, though. This skill automates the whole loop behind one command.

## How it works

```mermaid
flowchart LR
    R[Change request] --> P[Planner]
    P -->|plan.md| B[Builder]
    B -->|code + build-notes.md| T[Tester]
    T -->|PASS| D[Report to user]
    T -->|FAIL: test-report.md| P
```

The main Claude Code session acts only as an **orchestrator**. It sets up the run, launches each role as a subagent, passes files between them and reports the result.

| Role | Gets | Produces |
|---|---|---|
| Planner | the request, project profile, codebase | `plan.md`: files to change, steps, acceptance criteria, test plan |
| Builder | the plan only | the code changes, `build-notes.md` |
| Tester | the request, plan and `git diff` (never the builder's reasoning) | `test-report.md` starting with `RESULT: PASS` or `RESULT: FAIL` |

## Design decisions

- **Hand-offs through files, not conversation.** Each agent receives file paths, not pasted history. Prompts stay small and every run leaves a readable trail in `.pipeline/runs/<change>/`.
- **Minimal context per role.** Only the planner explores the codebase. The builder opens just the files the plan names, so it spends its effort on writing code rather than searching.
- **An independent tester.** A fresh tester runs on every pass and judges the actual diff against the original request and acceptance criteria. It doesn't take the builder's word for anything and doesn't fix code itself.
- **Failures go back to the planner, not straight to the builder.** A failing test might mean a code bug, a gap in the plan, or an outdated test. The planner diagnoses which before anything else changes, which avoids patch-on-patch fixes.
- **The project profile is cached.** The first run records how to install, test and lint the project in `.pipeline/project.md`. Later runs skip the rediscovery.
- **Bounded autonomy.** It runs fully automatically, with three exceptions where it stops for a human: the request is ambiguous, an action is risky (deleting data, touching secrets or anything outside the repo), or it fails 3 fix cycles in a row.
- **A human stays in control of the code.** It works on a `pipeline/<change>` branch and never commits, pushes or merges.

## Usage

Copy this repo into `~/.claude/skills/pipeline/`, then in any project:

```
/pipeline add a "remember me" checkbox to the login form
```

## Repository layout

```
SKILL.md                 # orchestrator instructions
references/
  planner.md             # planner prompt template
  builder.md             # builder prompt template
  tester.md              # tester prompt template
```
