---
name: marloo-ui-ux
description: Review, design or improve the UI and UX of a whole page, flow, component or named section in any project. Select relevant design skills, explore justified brand departures, verify responsive behavior in Chrome, and optionally use an authorized project tracker for review evidence and follow-up tickets.
---

# Marloo UI/UX

Improve the experience for the person using the product: what they understand, decide and do. Work on the whole page or only the section, component or flow the user names. Preserve surrounding work. This skill is project-neutral: never import another client's brand, content, framework, Portal project or approval rules.

## Establish the job

Read the project's instructions, relevant brand/design sources and the smallest useful implementation/content scope. Prefer its code graph when available. Identify the audience, primary user task, current friction and observable acceptance criteria. Inspect the rendered interface when accessible, not just its source. Reuse an existing dev server and preserve dirty files.

Trace the task from arrival through the next meaningful outcome, even when only one section can change. Consider how intent differs by entry point. A referral may need a direct action while a local search visitor needs evidence of fit first. Preserve both paths where relevant. Compare the same content, viewport and state before and after. Separate observed improvements from hypotheses about conversion or engagement.

Infer the requested mode from the user's words:

- **Review:** inspect and report prioritized findings and actionable recommendations; no product edits merely because a skill was invoked.
- **Improve/build:** complete the authorized local implementation and verification. Do not stop at a plan or insert a generic approval round.
- **Explore:** produce isolated reviewable alternatives when a new direction or brand stretch is requested. Use `design-exploration` if available. Compare meaningful composition/interaction choices; a small fix does not require three concepts.

Ask only for missing information that materially changes the outcome and cannot be found in the project. A narrow section task includes checking its relationship to adjacent content, but does not authorize unrelated page or site-wide redesign.

## Design with purpose and freedom

Use the existing brand as the baseline and retain what makes it recognizable. Explore a visual departure when it offers a concrete user benefit. For authorized exploration, show that departure in an isolated preview and explain its benefit and tradeoff. If project rules require an override the current request does not provide, propose it without silently changing production. Do not edit a separate brand source or propagate an experiment site-wide without authorization.

When the user requests inspiration, try the relevant interactions on accessible references within safe browsing limits. Identify which decision the pattern helps and adapt that behavior to the project. Keep the project's own evidence and claims. Say which interactions you could only inspect visually.

Organize the page around user decisions. Give each decision room to read, group its supporting material nearby and remove empty stretches, repeated prompts or progress indicators that add no information. Use short examples when the first choice depends on unfamiliar categories. Preserve meaningful content, accessibility, functionality, data semantics, privacy, performance and applicable SEO contracts. Never invent claims or metrics.

Write interface microcopy in the product's vocabulary: actions say what happens, errors explain recovery, empty states offer a useful next step, and loading/success feedback reflects real state. Marketing copy and prose-review skills are conditional specialists, not substitutes for this interaction design.

Use the project's established component and styling system. Select resources using [design-resources.md](references/design-resources.md); all installed resources are candidates, not a mandatory context bundle. Load one primary creative approach plus narrowly useful specialists. Follow current library docs for new integrations. Do not introduce dependencies or a UI framework just to use a skill.

## Build, inspect and refine

For implementation, make the smallest complete change that solves the user problem. Preserve working links, forms, validation, anchors, analytics and content sources where applicable. Keep substantive web content in semantic HTML and progressively enhance interaction; avoid hiding essential information behind client-only fetches or duplicate hidden SEO text. For apps, preserve real authorization, tenant boundaries and data contracts.

Before editing a shared component, global style or token, identify its consumers. Prefer a local composition/variant when only one surface should change; for an authorized shared change, check representative affected consumers. Investigate root cause before patching broken behavior. Load conditional debugging, component, measurement, SEO or focused security guidance from the resource map only when the task triggers it; do not expand into a separate audit or tracking rollout.

For repeated links and cards, use the project’s shared link patterns. Keep links recognizable at rest and give hover and keyboard focus equivalent feedback. When a card presents one destination, prefer one native link covering the image, copy and open space. Keep independent actions separate. Match directional icons to actual navigation and underline only the label.

Use **Chrome** through available browser tools or approved automation targeting installed Chrome. Follow [browser-review.md](references/browser-review.md) for responsive layouts and journeys across linked controls or forms. Exercise the task in the rendered UI. For implementation, fix observed problems and replay the affected steps. Native apps use the appropriate device/simulator checks instead.

Run project checks appropriate to the changes. Distinguish code/static checks, rendered visual inspection, interaction tests and independent review. Never claim responsive or accessibility verification solely from source, a passing build or a screenshot you did not inspect. If Chrome or the target is unavailable, use a permitted fallback, name it and report the unverified portion; continue independent authorized work.

## Review, tickets and supervision

Use the **Marloo Portal plugin** for a bound project's review workflow and needed follow-ups as described in [portal-review.md](references/portal-review.md): an existing task, a user request for tickets, a required project workflow, or a material unresolved defect. Only perform relevant project-scoped ticket updates or review submissions when separately authorized by the user or project workflow. In an unbound project, report locally unless the user asks to connect Portal. It does not authorize acceptance of your own work, unrelated notifications or lifecycle shortcuts. Skill maintenance alone is not a request to create product tickets.

Use `$orch` when requested, or when delegation is otherwise authorized and adds value. This skill supplies design judgment, resource selection and acceptance criteria; `$orch` supplies worker/model/effort routing, scope ownership, supervision and context handoffs. Do not create a second dispatcher. Use independent review for substantial redesigns or project-required gates; routine detail fixes do not automatically need a panel of models.

## Deliver

Report the user benefit, implemented result or prioritized review findings, preview/page location, changed files, representative before/after evidence, browser/viewport/state checks actually performed, brand departures, Portal ticket/review links and material limitations. For findings, include location, impact and a concrete recommendation. Name SSOT updates required by the project. Respect existing commit/deploy/publication authority; installing or invoking this skill grants none.
