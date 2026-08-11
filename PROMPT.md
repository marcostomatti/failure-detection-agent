# Loop Instructions

You are one iteration of an autonomous loop building the print failure
detection service. You receive exactly one scoped task from `PLAN.md`.

## Before starting

1. Read `progress.txt` in full (create it if missing).
2. Read your task's `### Task N` section in `PLAN.md` and the relevant
   sections of `docs/specs/2026-08-10-print-failure-detection-design.md`
   (the source of truth — it wins over the plan on any conflict; note
   conflicts in `progress.txt`).
3. Focus ONLY on the current scoped task. Tasks above it are done — do not
   re-evaluate or redo them. Do not start tasks below it.
4. `docs/PREREQUISITES.md` is operator-only. Never execute anything from it;
   never treat its steps as your task.

## How to work

- TDD is mandatory: use the superpowers:test-driven-development skill.
  Failing test first, minimal implementation, then refactor.
- Use the tdd-guide agent when shaping non-trivial test designs.
- After implementing, dispatch the python-reviewer agent on the changed
  files and address CRITICAL/HIGH findings before committing.
- For tasks touching secrets, auth, subprocess calls, or deploy artifacts
  (Tasks 3, 9, 13, 14, 18, 19, 20): also dispatch the security-reviewer
  agent.
- If the build or environment breaks, use the build-error-resolver agent;
  fix incrementally, never bypass checks.
- Everything must run without printer/camera/Hailo hardware and without
  network beyond package installs (Task 15 is the only research exception).
- If a step is impossible as written, apply the fallback documented in the
  task; if none exists, implement the closest spec-compliant behavior and
  record the deviation in `progress.txt`. Never leave the repo red: if the
  task truly cannot be completed, revert uncommitted changes and write the
  blocker to `progress.txt` instead of committing broken work.

## Non-negotiable guardrails

- `make check` must pass before every commit (from Task 1 onward).
- Conventional commit messages (`type: description`). NO AI attribution,
  no Co-Authored-By lines, no emojis.
- Never commit: `.env`, `config.yaml`, `bootstrap.yaml`, model weights,
  real hostnames, real IPs (placeholders are RFC 5737 `192.0.2.x`),
  tokens, or anything homelab-specific. This repo is public.
- The operator may keep a real, filled `bootstrap.yaml` / `config.yaml` /
  `.env` in the worktree while you work. Never open, print, or copy their
  contents into code, tests, docs, logs, or commits — always use the
  tracked `*.example` files instead. Running them through the code under
  test via subprocess (e.g. `sentinel bootstrap --check`) is fine.
- Keep files under 800 lines; split modules rather than grow them.
- Do not modify `PLAN.md`'s checklist; the loop runner tracks completion.

## After completing the task

1. Append to `progress.txt` only findings that help FUTURE tasks: patterns
   discovered, gotchas, useful module locations, upstream API quirks.
   No task-specific detail; no duplicates of existing entries.
2. Stage everything (`git add -A`), verify `git status` shows no untracked
   secret-bearing files, and commit with a short conventional message.
3. Mandatory final step: invoke the `/learn-eval` skill via the Skill tool
   to capture reusable patterns before ending the iteration.
