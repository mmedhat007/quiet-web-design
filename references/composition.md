# Composition and worked redesigns

## Start with an inventory

For each visible object record the question it answers, frequency of use, consequence of missing it, action it enables, and where else it appears. Use that inventory to decide what remains visible.

- Keep information in the main view when it changes the next decision. Elevate rare but urgent problems when they require immediate intervention.
- Combine items when they describe the same entity over the same time range and serve the same decision. Keep different scopes explicit. Available cash and total balance can look similar and mean different things.
- Move optional explanation, history, and advanced settings into details. Preserve a visible route back to every displaced function. Never silently remove permissions, exports, warnings, or required disclosures.
- Keep repetition when it helps comparison or preserves context after scrolling. Otherwise give a value one clear home.
- Write the reading order in plain language. If it sounds like a list of widgets, rewrite it as questions a user would ask.

## Choose a composition by task

| Main task | First surface | Support | Common mistake |
| --- | --- | --- | --- |
| Understand performance | Trend with current value, period and comparison | Breakdown and source records | Four KPIs with no explanation of change |
| Clear a queue | Prioritized rows with scope and next action | Counts as working filters and a detail drawer | A tall chart pushing urgent work below the fold |
| Inspect one entity | Identity, current state and action | History, related records and settings | Equal cards for unrelated facts |
| Explore relationships | Navigable map with a clear entry point | Search, list alternative and selected detail | Making people rotate a scene to find a known item |
| Sell a product | Specific promise and a real product demonstration | Evidence, objections, next step | A decorative hero with no product evidence |

Align edges across rows. Start with equal widths for peers, 7/5 or 8/4 for a primary view plus supporting context, and full width for dense comparison. Test against the longest meaningful label, the widest figure, and the minimum readable chart width. Change proportions or stack when content stops fitting. Never stretch a short tile with filler to force symmetry.

## Worked example A — financial dashboard

The reference starts with a dark purple dashboard, permanent sidebar, gradient greeting, four number cards, a line chart, colorful payment card, transactions, and a donut. The final view has a pale canvas, compact navigation, two connected blue focal surfaces, and quieter records beneath. Reconstruct the decisions in this order.

1. **Audit spacing and emphasis.** The welcome banner has the strongest contrast, yet the user needs their money position. Remove sparkles, promotional treatment, and redundant introductory copy. Retain a plain greeting if useful. Use a descriptive title on a professional reporting screen.
2. **Strip color temporarily.** Make the chart, card, and headings readable in neutral tones. Align the title and overview to the same left edge. Use one baseline for peer amounts and one scale for supporting labels. If the greeting still wins, reduce its weight or vertical space.
3. **De-duplicate the KPI strip.** Place balance in Overview, card balance beside its limit, and groceries and clothing in the spending breakdown. Check units and periods first. Restore a compact comparison row if removing it slows a frequent cross-category comparison.
4. **Move actions to their scope.** Create report belongs near the page title when it covers the page. Period belongs in the affected chart. Place card actions beside the card only when they really operate on that card. Make the target account explicit before a transfer.
5. **Recover horizontal space.** A few short destinations can move to the top. Retain a sidebar for nested workflows or frequent cross-section switching. Map every old destination to a reachable new location. Avoid hiding core work behind an ambiguous icon.
6. **Give the primary row a shared identity.** Allocate more width to the time series. Align both headings and headline numbers. Carry navy to blue through the overview and related card panel. Keep records beneath neutral so the eye sees one financial summary followed by evidence.
7. **Choose meaningful detail.** Show stacked card edges when multiple cards exist, with a count and selection control. Show a single card for one account. Use bars for amounts per interval and a line for continuous balance. Changing chart geometry requires checking the actual measure.
8. **Improve comparison.** Named category amounts are faster to compare than unlabeled slices. Use sorted rows when categories grow. Keep the donut only when share of a known whole matters. Include totals and an accessible text equivalent.

A starting desktop sketch follows. Each vertical division represents alignment, not a visible border.

    Brand     Destinations                              Account
    Page title                                    Create report
    Overview + period          7/12 | Cards + selector      5/12
    Balance + trend                 | Limit, actions, stack
    Recent activity                 | Spending by category

On mobile keep the account and scope visible, then balance, primary action, and the next most important task. Move the secondary breakdown down. Avoid squeezing the original grid into two miniature columns.

## Worked example B — lead recovery operations

An owner checking weekly performance needs recovered bookings and their source. An operator answering customers needs overdue conversations. The same data deserves two different first views.

For the operator, move the response-time chart below the queue or to Analytics. Turn counts into selectable filters such as “Overdue 12” and “Unassigned 4” with an explicit active state. Put customer, last contact, wait time, owner, and next action in aligned columns. Open history in a drawer. After assignment, update counts and preserve the filtered queue. If the row leaves the current filter, explain why and focus the next row.

For the owner, lead with confirmed bookings over a labeled period. State what qualifies as recovered. Distinguish attributed bookings from incremental lift. Link the chart to underlying conversations. Avoid fabricated revenue, placeholder growth, and decorative sparklines.

## Worked example C — public website

Replace a vague headline, looping background, two competing buttons, and three generic feature cards with a concrete promise, one primary action, and a real product state demonstrating the promise. Follow the visitor's questions through how it works, credible evidence, constraints, and next step. Alternate composition only when the content changes. Repeat the same action wording for the same destination. Use actual customer proof or omit it.
