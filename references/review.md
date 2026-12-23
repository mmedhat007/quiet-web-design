# Visual QA and correction loop

Inspect real rendered screens whenever tooling allows. Use the project's existing preview and testing setup. Keep test data isolated. For critique-only work, apply the same checks to the supplied evidence and identify what cannot be tested.

For app interfaces, run the [browser scale audit](production-scale.md) before judging the composition from screenshots.

## Run the passes

1. **First glance.** Capture the entire viewport without a cursor or hover state. Look at thumbnail size. Name the first three things that draw attention. Compare with the brief. If navigation, decoration, or a secondary metric wins, remove emphasis there before enlarging the intended focal point.
2. **Grayscale.** Temporarily desaturate the view. Can you identify the main figure, selected item, active tab, and primary action? Fix missing distinctions with placement, weight, shape, or labels. Restore the intended palette.
3. **Geometry.** Inspect at full size. Trace the left edges of title, content and rows. Compare top baselines, internal insets, icon alignment, component heights, and gutters. Check the bottom and edges of the viewport. Correct shared tokens before patching individual items.
4. **Real content.** Try zero, one, many, a long customer name, a large currency value, negative change, missing data, a long category label, and a failed request where applicable. Check that wrapping preserves the action. Confirm that 0, unknown, and loading look different.
5. **Responsive.** Start at 1440×900, 1024×768, and 390×844. Resize between widths and check 320px or equivalent reflow. Look for unintended page scrolling, clipped menus, crowded controls, offscreen tooltips, and hidden actions at 200% zoom. Check a short screen with an open form. Repair layout before shrinking text.
6. **Operate it.** Complete the primary journey using pointer and keyboard. Test visible focus, tab order, touch alternatives, drawer return, validation, cancel, saving, and reload where persistence is expected. Inspect open overlays as carefully as the default page. Confirm accessible names, meaningful heading order, and reduced motion. Target at least 4.5:1 contrast for ordinary text, 3:1 for large text and essential interface graphics, and comfortable 44px touch areas where possible.
7. **Compare.** View neighboring screens and the original side by side. Confirm that repeated actions have the same style and wording. Check for lost functionality. Run relevant project tests, build checks, and browser console checks. Re-capture changed screens after fixes.

## Diagnose the result

| Symptom | First correction |
| --- | --- |
| Looks like a dashboard template | Remove duplicate metrics and wrapper cards. Give the main task more space. |
| Looks empty | Move real evidence or the next action closer to the decision. Reduce excess container height. |
| Looks cluttered | Consolidate actions by scope, shorten duplicate copy, and reduce competing backgrounds. |
| Everything feels the same | Increase the difference between primary and secondary type. Reconsider column proportions. |
| Looks polished but feels slow | Remove entrance sequences, expose frequent actions, and preserve context after edits. |
| Desktop works, mobile fails | Reorder by task priority, allow wrapping, and switch layout at the point of collision. |
| A new page feels unrelated | Compare its font roles, surfaces, control states, icon family, action wording, and gutters with an existing page. |

Fix blocked tasks and incorrect data first, then hierarchy and layout, then finish. Stop when the intended task works, important states are legible, and the hierarchy survives real content and viewport changes. Report missing checks accurately. Do not claim a visual inspection from static code alone.
