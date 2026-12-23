# Project adapter

Create root `.orch.md` only when the owner asks you to set the repo up. It is a short map to project truth. It is not a second policy and not a copy of this skill. Confirm each path before you write it. Do not copy another repository's runner, routing, limits, release rules, or QA rules.

Record these facts. Use `unknown` or `not configured` when you have not seen the evidence.

- Project identity, the instruction files that apply, and who can approve.
- The runner and its dry-run and run interface, or the phrase "serial work in this checkout" when there is no runner.
- Where routing and limits live, and who reviews independently. If the project requires a runner/config, a missing required config blocks that dispatch, not ordinary authorized local work. Without a required project config, use available host settings and the shared routing defaults; do not invent a missing-config gate.
- The exact check commands and the fixtures those checks are allowed to use. Do not infer a safe database from an env file name.
- Where checkpoints and the local learning notes live. Create a file only when the task needs it.
- The issue tracker and the test inventory, and who may update them, or "none".
- Shared supervisor: the installed `orch/SKILL.md`. Project-specific orchestration belongs in root `.orch.md`, not another discoverable `orch` skill. Shared learning: `orch/references/learning.md`. Record an absolute installed path only when the project skill cannot find the sibling any other way. Do not commit a machine-specific path when a portable description is enough.

On first use in a repository, check that those references exist and match the project rules. Discovering the files does not prove a worker, a browser, or a provider actually ran. Prove those on an authorized task, with the project's runner and limits.
