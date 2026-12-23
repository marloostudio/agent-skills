# Templates

## Worker brief

Save as `<scratchpad>/briefs/<group>.md`. Codex and Grok prompts inline this file with absolute paths. A relative "read the common brief" line is not enough.

```
# Brief: <short title>
You are a single worker. Do not spawn subagents or agent CLIs. Ordinary task/check commands are allowed within this brief's permissions.
Directory: <absolute worktree>
Goal: <one outcome>
Provider: <name> · model/effort: <requested>
Task-fit reason / required tools: <short reason>
Primary skill / design mode: <path or none; production/exploration when relevant>
Budget: <context/runtime/attempts; reserve for checks and handoff>

## Read first
- <repo AGENTS.md or CLAUDE.md, and the rules that apply>
- <common brief, absolute path>

## Allowed files
- <paths>
Anything else, including shared files, stays untouched. Describe the shared change in the report.

## Rules
- Re-read a file immediately before editing. Small exact-match edits. Leave other people's changes in place.
- No git commit, push, reset, stash, or checkout, and no installs, unless the brief says otherwise.

## Steps
1. ...

## Verify
- <command> → <expected result>
Run checks in the foreground. Report once.

## Log
Append one line per step to <absolute log path>: read, decided, edited (file + section), check result.

## Reply
Under <N> words: what changed, checks and results, flagged items.

## Handoff
If the lead asks, stop editing and append a HANDOFF block to the log. Reply with that block only.
```

## Worker handoff block

```
HANDOFF
Done (file:line):
Remaining:
Files touched:
Checks/exits and revision/hashes:
Attempts/budget used and remaining (unknown if unavailable):
Next bounded action:
Open questions:
```

A fresh worker gets the original brief path, the same allowed files, and this block. It does not get the previous transcript. Prefix its log lines with `agent2:`.

## Fix brief

One common file for rules that apply to every fix. Per worker: numbered items with file and section, then "re-run the checks, append the log, reply under 150 words".

## Lead HANDOFF.md

Update at every phase change. Keep it short enough that a new lead can continue.

```
# Handoff — <task> (<date>)
Repo / branch / HEAD / dirty paths
Committed: yes/no
Owner goal:
Integration owner:
Rules: AGENTS.md, .orch.md, this skill
Done:
In progress: unit | brief | log | provider/model/effort | worker ID | worktree | state
Source hashes and evidence freshness:
Attempts/budget used and remaining:
Remaining:
Usage this phase: <figures or unknown>
Owner decisions pending:
```

## Checkpoint

At a phase boundary, keep one checkpoint under 300 words. If the project workflow sets a different cap, use that cap for the project's own checkpoint file.

```
Authorization:
Project / root / run id / phase:
Branch / HEAD / relevant hashes:
Owners:
Acceptance / evidence:
Commands / exits:
Attempts and limits left:
Requested settings / observed settings:
Usage: <figures or unknown>
Blockers and what releases them:
Next action:
```

Resume from these facts. Do not relaunch a worker as the way to remember state.

## Paste prompt

Emit this once when the chosen provider is undispatchable. Fill every field. Use this for an unavailable pinned or user-selected provider. Unpinned supervisor selections may be rerouted under the core rule.

```
# Paste prompt — <provider> unavailable

Directory: <absolute worktree>
Model / effort: <provider, model, effort>
Do not switch provider.

Goal: <one outcome>
Allowed files: <paths>
Project rules: <absolute AGENTS.md or CLAUDE.md>

Expected output:
- files changed
- checks and exits
- usage figures, or the word unknown

Leave the patch in this directory, uncommitted.
Commit only if the owner already asked: branch <name>, message "<message>", do not push.
Put the reply in <absolute path for the reply file>.
```

## Review prompt

"Review <spec or diff scope> against <project rules>. Read only. Write findings to <scratchpad>/review/<name>.md as: item, file:line, severity, blocker yes/no, suggested fix. Reply under 100 words with APPROVED, APPROVED WITH CHANGES, or REJECTED."
