# Marloo Portal review and follow-ups

Use the installed **Marloo Portal plugin** and its `marloo-portal-fast-path` skill (often exposed as `marloo-portal:marloo-portal-fast-path`). Discover its actual tools in the current host and read the skill before Portal operations. Do not invent endpoints, schemas, credentials or workflow events. Prefer a project-scoped connection over a general connection covering the same project.

## Bind the correct project

Portal applies when a project is already bound and this task has an existing ticket, the user requests tickets, its workflow requires review records, or there is a material unresolved defect worth tracking. If the current project has no Portal binding and the user did not request connection, keep findings local; do not search the account for somewhere to post them.

Use the project explicitly named by the user or bound by workspace instructions. If ambiguous, use the advertised project-list tool once and select the sole matching project; ask only when several plausible matches remain. Never guess from a similar client name, attach work to another project or use broader credentials to retry a denial.

For an existing ticket use the execution brief and applicable workflow rules before modifying it. For new findings search the project's existing tickets first with the advertised search/list capabilities; update a matching ticket or create a focused new one only when needed. Honor assigned owners and project permission gates.

## What belongs in the Portal

- An existing task's reviewable implementation, sanitized before/after evidence, exact checks and unresolved gates.
- A material UI/UX, accessibility or responsive defect discovered during the scoped task, especially an unresolved or out-of-scope follow-up.
- A substantive design proposal requiring a later decision/review, when the project uses Portal for that workflow.

Do not flood the board with one ticket per cosmetic observation or create a ticket for every successful small edit. Group related issues around one outcome. A review-only request allows findings/tickets when needed under this skill, not product edits or an assignment change.

Include a concrete title, page/route and affected component, user impact, reproduction with viewport/state, observed versus expected behavior, recommended scope, acceptance criteria and sanitized evidence links. Use priority grounded in impact; distinguish a bug from a design option. Link an existing parent/task when appropriate. Exclude secrets, customer data, private browser contents and machine-only screenshot paths that reviewers cannot open; use approved attachments or accessible artifacts when supported, otherwise state the evidence location's access limit.

## Submit for review

Use advertised workflow actions/events for work submission and blockers, following the task's execution brief and ownership rules. Request the relevant design/QA review when supported. The Portal records and coordinates review; do not assume it generates an independent design verdict. If an independent reviewer is needed, use the authorized project reviewer or `$orch`, then record their actual findings and revision/evidence.

An author never marks their own work accepted/complete where independent review is required. Do not bypass gates with direct status patches or label a submitted task verified without evidence. Ticket creation/review submission requires the user or project workflow to authorize it, but unrelated emails/chat notifications, publishing and release remain outside this skill.

If the plugin is missing, disconnected or denied, continue useful local work. Keep a concise pending ticket/review draft in the project's approved location, report `Portal: not synchronized` and the blocker, and do not claim a ticket was posted. Never install a guessed integration or expose a token to make the workflow appear complete.
