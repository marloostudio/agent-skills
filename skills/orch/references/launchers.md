# Launchers and identity check

This file provides known launcher examples; confirm flags/models against installed help before use. Project harnesses supply their own launch interfaces. The skill tells you when to launch. Project routing can pin a provider or a model. A pin overrides the default pick. Do not invent flags, model ids, or a substitute for an explicitly selected/pinned provider. Unpinned supervisor selections may be rerouted as the core describes.

Denied on every host, and denied in local settings: `codex --dangerously-bypass-approvals-and-sandbox`, `codex --yolo`, `grok --always-approve`, `--permission-mode bypassPermissions`.

## Identity check

Run this before every launch. Record all four fields in the unit log. A missing field means you do not launch.

1. Command path. `which <argv>`, then `readlink` until the path is a regular file. Record the argv and the resolved file.
2. Version. `<argv> --version`. Record stdout. A non-zero exit means undispatchable.
3. Provider. Decide from the resolved file and the version text, not from the argv spelling.
   - Version text that starts with `grok`, or a resolved file inside a Grok install, is Grok. Argv `agent` and argv `gork` have both resolved to the Grok Build binary on a machine where Cursor's CLI is `cursor-agent`.
   - Version text `codex-cli` is Codex (OpenAI Codex CLI, a node binary).
   - Version text from `cursor-agent` is Cursor. Argv `agent` is Cursor only when the resolved file is the Cursor binary.
   - Gemini only when the resolved file is the Gemini CLI.
4. Working directory. The absolute worktree you will pass (`-C`, `--cwd`, or the directory you give an in-process subagent).

Dispatchability, after the four fields:

- Binary missing, version failing, or the provider reporting no usable model: undispatchable. Preserve a pinned/user-selected provider and emit the paste prompt. For an unpinned supervisor selection, record the failure and select another adequate available provider.
- Grok says it is not authenticated: stop. Ask the owner to run `grok login --oauth` in a normal terminal. Do not run login from a headless worker.
- A remembered path or a version from an earlier day is not this check.

Evidence the worker ran, all of it:

- The log file exists and contains the worker's output, not only the prompt you sent, or the host completion names that task id and includes the reply.
- The exit code is recorded.

Without that evidence, write "did not run".

## Claude

Use an in-process agent only on a host that actually exposes Claude workers; a generic native child is not automatically Claude. Otherwise inspect the installed `claude --help` and use its supported headless interface or the project harness. Record provider, requested model/effort and worktree. Never label a Codex-native child as Claude.

Use the core routing reference for task fit and effort. Confirm available model IDs/aliases and supported effort values in the host or installed CLI help. Project pins win; strongest-tier implementation is appropriate when justified and allowed.

Background the subagent and wait for the completion notification. That notification is the evidence. Record `subagent_tokens` when it is present.

Name the subagent by its unit so a later message can resume it. Resume a healthy rate-limited subagent. Start a fresh one only with the handoff block.

## Codex

Read-only:

```
codex exec -C "<dir>" -s read-only -o "<log>.md" "<prompt>"
```

Edits. Close stdin every time, including a background run. Without it, `codex exec` can wait on "Reading additional input from stdin..." and produce no edits.

```
codex exec -C "<dir>" -s workspace-write -o "<log>.md" "$(cat <brief>.md)" < /dev/null
```

`-m <model>` when the brief names a model. The previous dispatcher set effort with `-c model_reasoning_effort=medium` for small units and `high` for larger rewrites. If that flag is rejected, stop and record the error.

`--json` when you need usage. Record token or cost fields that those events actually contain.

These example sandbox modes limit writes to their configured roots. Put logs in an allowed location. Network, localhost and browser access depend on the actual host/sandbox configuration; inspect it rather than assuming they are absent. Assign checks to a worker with the necessary access, and state browser ownership in the brief.

The `-o` file plus the exit code is the evidence.

## Grok

Always pass `--permission-mode`. The config default on at least one host is always-approve, which these launches must not inherit.

Read-only:

```
grok --cwd "<dir>" --permission-mode plan -p "<prompt>" > "<log>"
```

Edits. `--permission-mode acceptEdits` alone denies shell and denies writes in the working directory in headless mode. A denied action aborts the run, so the allows have to cover every write and every shell command the brief requires. Replace `<dir>` with the worktree. Pass one Bash allow per command prefix the brief needs.

```
grok --cwd "<dir>" \
  --permission-mode acceptEdits \
  --allow "Write(<dir>/**)" \
  --allow "Edit(<dir>/**)" \
  --allow 'Bash(<cmd>:*)' \
  -m "<verified-model-id>" \
  -p "<prompt>" \
  > "<log>"
```

Use the model selected for this task from the installed provider's available IDs or project routing; do not assume an old default. `--output-format json` when the brief asks for structured output. `--output-format plain` is the text log.

Run long jobs in the background and wait for the notification. The log file plus the exit code is the evidence.

Usage: run `grok usage` when that subcommand exists and record figures it attributes to the run. If the output is account-wide, or the subcommand is missing, write `unknown` for the run.

## Cursor

Resolve `cursor-agent` only. A logged-in install can still have no model for the account. When the version check fails, or the provider says no model is available, emit the paste prompt. This file has no Cursor edit argv. Do not invent one.

## Gemini

When `which gemini` fails, emit the paste prompt. This file has no Gemini argv. Do not invent one.
