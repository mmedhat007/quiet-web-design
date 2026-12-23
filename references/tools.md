# Choosing help and verifying the work

## Select capabilities by the problem

Check the current host's skill and tool inventory. Names and availability differ between Codex and Claude Code. Cached files alone do not establish that a plugin is enabled. Use the active host's invocation method, read the selected skill's instructions, and follow applicable permissions. Use the smallest set that solves the actual gap. Do not install dependencies, authorize integrations, or delegate solely because an entry appears here.

| Trigger | Relevant capability if available | Concrete output to bring back |
| --- | --- | --- |
| Ambiguous product scope or competing user roles | product-management:feature-spec or design:user-research | Critical journey, evidence gaps, success criteria |
| User explicitly requests a rigorous interview | grill-me | Resolved product decisions. Skip for routine design work |
| Established component library or duplicated styles | design:design-system-management | Map existing tokens, variants, and gaps before introducing new ones |
| UI works but still feels generic | design:design-critique or impeccable | Ranked issues tied to screenshots and specific corrections |
| A signature interaction needs implementation guidance | frontend-design or design-taste-frontend | One composition or implementation technique compatible with the chosen theme |
| Confusing navigation, labels, error messages | design:ux-writing or copy-editing | Short, consistent language that explains action and consequence |
| Public page conversion or non-signup lead form | page-cro or form-cro respectively | Specific friction points and a measurable change. Avoid applying sales tactics to operational workflows |
| Unclear chart, aggregation, or comparison | data:data-visualization or data:data-validation | Validated measure, chart encoding, and edge cases |
| Accessibility defect | design:accessibility-review or a11y-debugging | Reproducible keyboard, semantics, focus, or contrast fixes |
| Interactive browser testing | chrome-devtools, webapp-testing, browser control, or project Playwright suite | Rendered evidence plus a reproducible task check |
| Slow first meaningful content | debug-optimize-lcp or browser performance tools | Measured bottleneck and a comparable follow-up trace |

When a specialist is absent, do the corresponding narrow check directly using these guides and project tooling. Never invent its findings. Keep explicit user preferences and the established theme consistent across guidance. Avoid competing aesthetic presets or a second full design workflow. Stop adding tools once the question is answered.

## Browser loop for an implemented UI

1. **Find the target.** Respect the requested browser or attached tab. Otherwise prefer an isolated Chrome or Chromium preview for local work. Inspect package scripts, existing servers, and test configuration. Reuse the correct preview or start the project's documented local command. Confirm the rendered route and role. Never point test writes at production.
2. **Record a baseline.** For an existing product, inspect the real starting state before significant edits. Use matching viewport, zoom, theme, data, scroll position, and application state for comparisons. Keep customer data out of shared screenshots. For a new build, inspect the first working neutral layout early.
3. **Exercise the product.** Use visible roles and labels. Test one complete primary task, a realistic interruption, and a return path. Use disposable fixtures for mutations. Stub outbound messages, purchases, invitations, and destructive actions. If no safe test environment exists, stop before the external effect and report the boundary.
4. **Look at the pixels.** Open and inspect the screenshots. Capture the initial viewport, the most complex open state, and a narrow viewport. Check the rest of long pages separately. Inspect computed styles, overflow, focus, console, or failed requests to explain visible defects. A saved screenshot that nobody examined is insufficient.
5. **Correct and repeat.** Fix the shared cause first. Reproduce the same interaction and compare like for like. Recheck a neighboring screen when a shared component changed. Run the appropriate build and existing checks. Close temporary sessions and stop only servers you started when no longer needed.
6. **Be precise about evidence.** Distinguish a rendered screenshot, tested interaction, automated assertion, and unverified hypothesis. If Chrome is unavailable, try another authorized browser or existing test runner. If rendering is impossible, run static checks, identify what remains unverified, and request a specific missing input only when needed.

### Example acceptance check — filtered record drawer

Use a test record in a filtered list. Open Details by keyboard, check focus and scroll, enter Edit, trigger validation, correct the field, save once, and verify the updated value after reload. Repeat at mobile width with a long title. Confirm the dropdown does not expand into the page, the footer does not cover the last field, and closing returns to the right row. Check cancellation separately. If the task only changed label alignment, narrow the check to affected labels, variable content lengths, and adjacent controls.
