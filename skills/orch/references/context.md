# Fresh tasks, compaction and succession

Apply to the supervisor and every worker. Context capacity is not cumulative billed tokens: use exposed context/remaining indicators. Unknown limits stay unknown. Do not assume every model has a 150k or 200k window.

## Start and budget

- One independent outcome per fresh worker. Reuse healthy workers for related corrections, not unrelated tasks.
- Bound scope before launch. Reserve room for results, review, corrections and handoff; roughly a quarter of a known window is a starting reserve, not a host limit.
- Pass paths, decisions and necessary snippets. Link artifacts instead of replaying transcripts. Retrieve exact source on demand.
- Keep detailed logs outside the conversation. Summarize checks by exit, relevant counts and artifact path. Do not dispatch agents merely to watch processes or summarize passing logs.

## Checkpoint early

Before context operations and at phase boundaries save the brief and a checkpoint, normally under 300 words, in the existing project location or ignored durable scratchpad. Include authorization, repo/worktree, branch/HEAD, dirty ownership, run/unit IDs, acceptance, done/remaining work, evidence paths/hashes, blockers, next action, settings and budget used/remaining. Never include credentials or customer data.

With reliable indicators, roughly 60% occupancy is a checkpoint reminder and 75% a compact-or-handoff reminder. These are adjustable heuristics, not measured limits; act earlier if the next step would consume the reserve. Without indicators use warnings, lost decisions, contradictions, repeated loading or a long phase transition. Do not wait for overflow.

## Compact or replace

1. Finish or safely pause an atomic edit; preserve partial patches. Update the checkpoint and task table. Record live worker IDs/worktrees/logs so a successor will not duplicate them.
2. Use documented native compaction if supported. Never send a guessed `/compact` to a shell or assume chat text executes it. Afterward read the checkpoint and only necessary source/evidence.
3. Close/interrupt an old worker and confirm it stopped writing before transferring ownership. Give a fresh worker the bounded brief, handoff and remaining budget. Reconcile branch/hashes.
4. Before supervisor succession, finish/pause writers and confirm stopped status, or verify that the host preserves workers across sessions and supports reconnecting to them. In the latter case record their exclusive scopes, live IDs and exact reconnection steps. If neither is possible, report that blocker and never launch replacement writers over possibly active work. Use a supported session-continuation tool if exposed; otherwise save `HANDOFF.md` and a paste-ready prompt. State that automatic chat creation/compaction was unavailable; never claim it happened.

Resume prompt: `Use $orch to resume <absolute checkpoint path>. Read the checkpoint and project instructions, reconcile active workers and source hashes, then continue the next bounded action. Preserve prior authorization, attempts and gates.`

An unrelated request belongs in a new session when supported; finish/checkpoint the current task first. Clarifications stay with their task. Compaction is not new authorization or a budget reset. A healthy rate-limited worker may resume; blind relaunches do not solve quota or permission gates.
