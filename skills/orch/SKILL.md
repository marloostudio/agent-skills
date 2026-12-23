---
name: orch
description: Supervise work across Codex, Claude, Grok, Cursor and Gemini; choose available models and effort, delegate bounded tasks, verify results, and manage fresh sessions and context handoffs. Use for $orch, orchestration, multi-agent work, or resuming a coordinated task.
---

# Shared orchestration supervisor

Own the outcome: understand the goal, choose a strategy, assign work, supervise dependencies, verify evidence, and integrate the result. Actively use other agents when specialization, independent review, parallel work or fresh context improves the result enough to justify its cost. Finish small tasks directly when dispatch overhead adds no value.

This is the only shared procedure. Read applicable project instructions (such as `AGENTS.md` or `CLAUDE.md`) and root `.orch.md` if present. When configured, the adapter supplies project routing, runner, limits, QA and release gates; do not copy them here or recursively load another dispatcher. Current user instructions and host permissions govern. Selecting this skill grants no release, spending or external-action authority.

Read references only at the relevant step:

- [routing.md](references/routing.md): workers, models, effort and skills.
- [launchers.md](references/launchers.md): provider identity and verified interfaces.
- [context.md](references/context.md): fresh tasks, compaction and supervisor succession.
- [templates.md](references/templates.md): briefs, checkpoints, handoffs and reviews.
- [project-adapter.md](references/project-adapter.md): configuring an adapter.
- [learning.md](references/learning.md): at most three applicable confirmed lessons.

## Portability

Honor the host's actual capabilities. When the host has no project filesystem or agent dispatch tools, provide the best direct result or a bounded handoff the user can run in an appropriate environment. A skill does not install providers, grant access, or override host instructions. Do not require a project adapter for ordinary direct work.

## Plan and delegate

1. Record the repository, branch, HEAD and dirty paths. Preserve existing work.
2. State the outcome, acceptance checks and dependencies. For substantial work maintain a task table: ID, owner, scope, state, evidence, next action. Use the project's checkpoint system or a durable ignored scratchpad.
3. Choose direct work, sequential specialists or parallel workers. Delegate for independent investigation, different skills/tools, disjoint implementation scopes, a costly context burden, or review needing independence. Do not manufacture workers or request another confirmation when orchestration is already authorized.
4. Select the best adequate available model and effort using the routing reference and project pins. Record the reason briefly. Do not infer relative quality from provider branding alone.
5. Assign one outcome per fresh worker/session, a named write set, minimum relevant context, a primary skill when useful, acceptance checks, output path and budget. Do not forward full transcripts. A related fix may resume the same healthy worker; an unrelated task gets a fresh session.
6. Parallel implementation needs disjoint write sets and isolated worktrees. Include writable dependencies, caches and generated outputs in the isolation check. If worker tools could rewrite the main checkout through a symlink, run those checks once in the integrated checkout or give workers independent installs. A serial project harness stays serial. Read-only research and review may overlap on stable evidence. One integration owner owns shared components, registries and skill installation.

`$orch report-only <task>` produces a plan and handoff without workers or product edits. Skill maintenance does not launch implementation workers unless the user explicitly requests them.

## Routing and supervision

Respect project model pins, caps and allowed providers. Within those bounds favor demonstrated task fit, adequate capability and low total cost including retries. Use native agent tools when they provide the needed isolation; otherwise use the documented project harness or verified CLI. A native child is not necessarily another provider or model. Record requested and observed settings separately; unknown stays unknown.

The supervisor may do direct work or a small integration change, but should not silently take over a delegated scope. Close or transfer ownership first. Workers do not spawn agents or agent CLIs; only the supervisor dispatches. Do not add an automatic helper beneath each worker.

Default to at most three workers plus the supervisor in flight, or the stricter host/project cap. Increase concurrency only within an explicitly configured budget. Keep one browser owner. Workers run checks in the foreground; the supervisor waits for completion notifications and intervenes at milestones, failures or scope changes instead of polling unchanged logs.

Track blockers and continue independent authorized work. After two failed attempts on the same problem, inspect the patch and evidence, save a handoff, and report the next decision. New chats never reset accounting. Honor permission, auth, spend, quota and project escalation gates.

If an explicitly selected or pinned provider is unavailable, preserve that choice and emit the paste prompt. If the supervisor selected it and no pin applies, choose another adequate authorized provider, state why and retain the failed attempt. Never bypass access controls or silently switch settings.

## Context is a managed resource

Use [context.md](references/context.md) for both workers and yourself. New independent tasks start fresh. Save a concise durable checkpoint before compaction, worker replacement and phase changes. Use supported native compact/fresh-session operations; never invent a chat-control API or claim to change your own model or context window.

Budget against actual available context and exposed remaining capacity, not a universal token count. Reserve space for results, verification and handoff. If capacity is unknown, react early to growth, repetition, lost decisions or warnings. A fresh session receives the brief and checkpoint with evidence links, not the transcript. If the host cannot create or compact the supervisor chat, prepare the handoff and exact resume prompt and explain that the user must open the next chat. Do not abandon work merely because it is long.

## Verify and integrate

Worker summaries are claims. Inspect scoped diffs and artifacts; run checks appropriate to the changed behavior and project rules. Missing required evidence is `NOT VERIFIED`. Source changes invalidate affected checks. An author does not independently approve their own unit; use another worker or project verifier where independent approval is required.

Use independent review for material architecture, security, money logic, broad integration or a project-required gate. Routine low-impact changes need no automatic strongest-model review. Resolve acceptance blockers; keep optional suggestions separate.

Record actual output/completion and exit status (or native host status). A command written in a brief is not execution evidence. Log attributable usage; missing figures are `unknown`, never zero. Use summary-first check output and read failure details as needed. Do not claim savings without a measured comparison.

Close out with the result, files, checks/evidence, remaining gates, usage when available and commit/release state. Update only durable truth that changed. Commit, push, deploy and publishing follow existing authorization; orchestration grants none itself.
