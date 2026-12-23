# Chrome and responsive review

For web work prefer the available Chrome browser connector/native browser tools for live inspection. Approved Playwright/Puppeteer automation can target installed Chrome when that is a better fit. Use documented tool capabilities and the host's browser/session rules. If Chrome is unavailable, name the actual browser/emulation used; emulated viewports are not real-device or cross-browser testing.

Open a task-specific tab and preserve the user's other tabs, sessions, browser settings and system preferences. Reuse the project's server. Do not start a competing server or silently switch to production when a local URL fails. Diagnose the address/port and state which target was actually checked. Use synthetic data and safe fixtures; browser review does not authorize sending real forms, bookings, messages or payments.

## Representative views

Choose representative phone, tablet and desktop sizes around the actual design. Replay the affected task at the narrowest supported width and on either side of a changed breakpoint. Include a short viewport for sticky layouts. Record dimensions and whether resizing or device emulation was used.

For before/after comparison keep route, content/data, authentication role, viewport, theme and interaction state consistent, or explain the difference. On shared component/style changes, check representative other consumers as well as the named page. Scope additional browsers/real devices to project requirements or a concrete compatibility risk; never describe Chrome emulation as cross-browser coverage. Use the installed `playwright` skill when terminal automation helps; preserve the project's runner and do not install another browser stack simply to satisfy a reference.

## When a preview becomes a shared layout

- Compare the approved preview with its real route, including the surrounding navigation. Use the same component with local data. Check the smallest and largest sets of options, missing imagery, long labels and location-specific exceptions. Compare headings, links, anchors, metadata and source attribution before and after.
- Test on the exact host the reviewer uses. Local and network previews can load different content or have different permissions for maps and address suggestions. Check both selection and manual entry. Report differences without exposing credentials.
- Sample the first, middle and final frames of motion during a slow scroll, a fast jump and a return visit. Watch for already-visible content dimming, counters obscuring real data or an image snapping back. Check reduced motion too.

## Follow the task

Scroll through the page in order. Inspect transitions between sections, then try the relevant paths below.

- **Links and cards.** Click or tap the image, text, and a blank corner of a single-destination card. Verify the destination, keyboard stop count and focus ring. Check new-tab notices and icons. Test ordinary links inside a paragraph and on a dark surface. For a grid, compare line counts and the distance to the next action using real titles. Shorten awkward headings before shrinking type, and allow natural wrapping on small screens.
- **Switching illustrated panels.** Test first use with a cold cache and rapid changes after loading. Watch for blank frames, replayed entrance effects and content moving below the panel. Check keyboard and touch selection, reserved image space and whether inactive links leave the tab order. Avoid making below-fold images compete with the hero.
- **Galleries and sources.** Check cropping and height with real images. Keep captions and attribution readable and tied to the right item when the grid stacks. Keep essential qualifications in view and let people expand supporting detail or follow a source link. Check the destination.
- **Topic controls.** Try the longest labels and largest values. Balance space between choices and their results. Check that selection, units and digits stay legible when controls wrap. Consider tabular figures for changing or aligned values.
- **Linked forms.** Start fresh at each entry point. An explicit choice should carry from the first prompt through planning to the final form. Exploring another option should leave that choice intact until confirmed. Enter synthetic details, go back, edit the choice and advance again. Check the summary, active controls and retained details agree. Compare the card height, action position and scroll offset across steps, including skipped fields. Reuse answers without prompting twice. Let errors and optional details expand naturally.
- **Navigation and feedback.** Try a direct link, repeat a jump to the same anchor and trigger validation. Check where focus and the viewport land after scrolling settles. Sticky bars should leave the destination, error and next action reachable. Repeat by keyboard and with reduced motion when scrolling or animation changes.

## Other checks as relevant

- **Slow loading.** If fields appear before scripts finish loading, delay the scripts and start typing or selecting immediately. After loading, advance and go back. Confirm the visible values, validation and any linked form still agree. When drafts are supported, try a fresh visit and a returning visit. New input should win over the saved draft. Untouched fields should restore as intended.
- **Layout:** overflow, clipping, text wrapping, section rhythm, visual hierarchy and reading order. Include 200% zoom when relevant to the change.
- **Interaction:** keyboard traversal, visible focus, touch targets, hover/focus/active/disabled states, menus, tabs, filters, accordions and dialogs involved in the task. Make sure mobile alternatives retain the same useful information.
- **States:** loading, empty, error, validation and success where the changed flow has them. Do not fabricate a passing state or use real production mutations to create it.
- **Accessibility:** semantics and labels, heading order, contrast, focus management and reduced motion. Browser checks are scoped evidence, not a claim of complete accessibility compliance.
- **Content/SEO:** when enhancing public content, reload without JavaScript where tooling allows. Check that essential information, links and source context remain available.
- **Performance:** avoid unnecessary client code, large assets, layout shift or animation work introduced for the redesign. Use project tooling when measurement is needed; never invent scores.

Inspect representative before/after captures alongside interaction results. After each fix, reproduce the original conditions and replay the path through the next step. Keep screenshots/traces in the project's approved ignored artifact location and submit sanitized evidence when needed. Report browser/version when exposed, viewport, state, result and artifact. If verification is blocked, retain the failure and mark that part unverified.
