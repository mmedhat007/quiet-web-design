# Components and behavior

## Build the path before the decoration

Walk through a representative task with realistic content. For each action identify its target, allowed state, feedback, failure recovery, and where focus returns. Preserve user context across the round trip. Prefer native controls when they satisfy the design and keyboard requirements.

### Navigation and commands

Use visible labels for core destinations. Mark the current location by weight or underline plus an accessible current state. Put one clear primary action at each decision point. Lower emphasis for alternate paths. A monitoring view can have no primary button. Use verbs with objects such as “Create report.” Keep destructive actions separate and recoverable where possible.

### Search and filters

Group search, dependent filters, and reset along one alignment line. Give search flexible width. Reserve room for the longest supported selection and the chevron. Start with a 14px inset and 36–40px reserved end space. Align heights and baselines. Keep keyboard focus visible. Test the open menu, selected option, scrolling, Escape, and native fallback.

When a parent changes, retain valid child selections and clear incompatible ones. Surface the active scope, result count, and a way to recover from zero matches. Use “8 ideas” instead of a detached 8. On narrow screens keep search visible and summarize additional filters with an active count. Never hide an active constraint.

### Tables and lists

Design one realistic row first. Emphasize the identifying field, align values by type, keep status legible without color, and put the likely next action within reach. Use quiet separators. Repeat headers for long comparisons. Test sorting, pagination, selection across pages, and bulk-action scope when supported. Prioritize columns for small screens. Keep related numbers in a horizontally scrollable labeled region when stacking would destroy comparison.

### Details and editing

Use a right drawer for inspecting a record while retaining the surrounding list or map. Open on a readable Details view. Provide a separate Edit action or tab, and open new records directly in edit mode. Show the title, context, primary information, and supporting details in that order. Keep option lists collapsed until invoked. Use visible labels and field-level validation. Preserve drafts on failed saves.

Start at 420–520px desktop width and full viewport width on phones. Keep close and save reachable without obscuring inputs. For a modal drawer provide a name, move focus inside, contain keyboard navigation, support Escape with dirty-state handling, and restore focus on dismissal. For a nonmodal inspector keep the surrounding workspace operable. Preserve filters, selection, and scroll. Explain if an edit moves the record out of scope. Use a dedicated page for long multistep work.

### Data visualization

1. Write the question the chart answers. For change over time choose a line, for separate interval totals choose bars, for ranking choose sorted horizontal bars, and for exact lookup use a table.
2. Label the metric, unit, date range, and comparison baseline. Distinguish zero from missing data. Start magnitude bars at zero. Mark incomplete periods. Do not smooth away meaningful spikes.
3. Remove redundant legends, heavy gridlines, crowded ticks, and duplicate numbers. Preserve enough scale to judge magnitude. Highlight the relevant series and mute context without losing readability.
4. Tooltips should show value, date, and unit without covering the selected point or clipping. Offer keyboard and touch access plus a summary or equivalent data table. Keep important values visible without hover.
5. Ensure filters, headline totals, tooltips, exports, and detail views use consistent scope. Explain legitimate differences. Never invent performance or business outcomes.

### Motion and depth

Use a short change of tone for hover, about 120–180ms for state changes, and 200–280ms for a drawer. Animate only the element whose state changed. Avoid layout shifts. Honor reduced motion. Keep essential information available at rest.

Use depth to explain collection, selection, or spatial relationships. For example, a card stack communicates multiple cards if a user can select them. A 3D map should support discovery through labeled groups, selection, reset, and a synchronized searchable list. Prevent overlapping targets, pause background motion during inspection, and offer an alternative to drag. Avoid continuous animation behind reading tasks. Remove a visual effect if it delays the first actionable frame or obscures the content.

## Complete the states

| State | Expected design |
| --- | --- |
| Loading | Reserve final dimensions and show which region is updating |
| Initial empty | Explain the missing prerequisite and offer a valid first action |
| No matches | Keep the current query visible and provide reset |
| Failure | Show what failed, preserve input, and give a safe retry |
| Saving | Prevent duplicate submission and show progress |
| Success | Update affected records and aggregates, then confirm close to the action |
| Restricted | Explain unavailable actions when useful and never reveal protected data |
| Stale or partial | Show freshness and mark unavailable values explicitly |
