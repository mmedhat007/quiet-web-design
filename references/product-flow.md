# Product decisions before layout

## Reconstruct the actual workflow

Start with what exists. Inspect the route, previous and next screens, permissions, data sources, and event handlers. Trace a realistic record from entry to resolution. Use supplied research, support themes, or authorized aggregate analytics if available. Label hypotheses. A visible button proves a capability exists only after its effect is verified. An event count alone cannot explain user intent.

For a new product, work from the brief and representative examples. Describe the smallest complete journey before adding navigation destinations. For an existing product, record a baseline and flag any change to a learned workflow. Preserve capability and business rules unless the user authorizes a change.

Complete this compact working brief for a substantial interface. Use one line per item.

- **Person and trigger** — Who arrives, from where, and why now?
- **Decision** — What must they know or decide before leaving?
- **Evidence** — Which fields, time window, freshness, uncertainty, and permissions affect that decision?
- **Action and result** — What changes, who sees it, and what proves success?
- **Recovery** — What happens if information is missing, stale, invalid, or the action fails?
- **Return** — Where do they go next? Which filters, scroll position, drafts, and selections should survive?

## Decide whether to ask

Look for answers in the task, prior decisions, the app, and project documentation first. Ask when two plausible answers would produce different primary tasks, data definitions, permissions, or expensive architecture changes. Give a recommendation and explain the consequence. Keep independent work moving. Do not ask the user to choose routine spacing, animation values, or components already covered by the theme.

- If the dashboard serves both agents and owners and the default role is unknown, ask “Who opens this most often? I’d lead with the overdue queue for agents and the booking trend for owners.”
- If “recovered revenue” could mean booked, paid, or attributed revenue, inspect the calculation. If still unresolved, ask for the definition before representing it as fact. Continue with confirmed counts if available.
- If the task is a visual cleanup of a working form, preserve field requirements, order dependencies, and submission behavior. Do not launch a product interview.
- If a private screen is inaccessible, use approved fixtures or ask for a sanitized example of the specific state. Never request credentials in chat.

## Decide what earns space

For every candidate element finish “Seeing this lets the user ___.” Then assign a home.

| Home | Admission test | Example |
| --- | --- | --- |
| Immediately visible | It changes the current decision or prevents a costly mistake | Time left to retry delivery |
| Beside the action | It is needed to act safely or understand the result | Account affected, cost, eligibility |
| Secondary section | It explains a pattern after the main decision | Failed attempts by courier |
| On demand | It answers an occasional question about one record | Full tracking timeline |
| Separate destination | It supports a different role, time horizon, or complex task | Monthly profitability analysis |
| Remove or combine | It duplicates the same scope or serves no identifiable task | Total repeated above its own chart |

When two items compete, favor the one that changes the next action. Then consider consequences of delay, frequency, and scan effort. A rare urgent exception can outrank a frequent routine task. Preserve required context, safety warnings, and access to moved features. Treat unknown usage as unknown. Do not delete features solely because analytics are absent.

For a KPI, check the definition, unit, denominator, period, useful comparison, owner, and route to investigate. A number that prompts no decision may belong in reporting. For a table, ask which columns someone compares across rows and which they only read after choosing one. Keep comparison columns visible. Put occasional fields in details.

## Walk the flow before coding

Map entry → orientation → selection → action → feedback → next task. For each transition record what the user sees, what changes in the system, and the escape path. Mark repeated input, needless navigation, uncertain ownership, and places people must remember information from another screen. Cut a step only if it adds no decision, protection, or useful feedback.

Choose the container based on continuity. Use inline controls for quick reversible changes, an inspector for comparing a record with a list, a dedicated route for long work or deep links, and a brief confirmation for consequential commitments. Avoid stacking overlays. Preserve browser Back behavior for navigable views.

### Worked example — delivery recovery console

A manager asks for a dashboard with shipped, delivered, failed, returned, courier charts, a map, and a customer list. A dispatcher needs to save orders before the retry cutoff. Sketch two alternatives.

1. Summary first. The manager sees rates and trends immediately. The dispatcher must scroll and correlate the failed count with retry eligibility.
2. Queue first. The dispatcher sees “Retry available” and “Awaiting customer” counts that filter the rows. Each row shows cutoff, latest attempt, owner, and next step. The manager gets a separate performance view with comparable periods and courier breakdowns.

Choose the second when dispatchers own daily resolution. A map earns space only if location changes routing. Failed and retryable are separate states. Never imply that every failed order is recoverable.

Walk one order. Filter to expiring retries, inspect the last attempt, verify customer preference, and request a retry in a test environment. While pending, prevent duplicate requests. A courier acknowledgement changes the state to retry scheduled, not delivered. If another employee acted first, refresh that row and explain the conflict. If rejected, preserve the input and show the reason. If the row leaves the filter, update counts, announce where it went, and focus the next row.

Compare both arrangements with the same tasks. Can the dispatcher identify the next order, explain why it is urgent, complete a retry, and continue without reapplying filters? Count avoidable steps and missing context. Report observed differences. Reserve claims about conversion or time saved for measured results.
