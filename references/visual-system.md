# Visual system

## Set a visual contract

Write down the product mood, primary content, density, alignment, font roles, neutral surfaces, action color, signature treatment, states, spacing, and motion before styling. Example for a finance overview — calm, left aligned, medium density, white on cool grey, dark controls, blue financial summary, flat square surfaces, tabular figures, short transitions. Reuse the same decisions on its reports and settings screens. A signature gradient can be absent on a utility screen.

Use existing theme primitives where possible. For a new unbranded product these are calibrated starting values. Keep the role names stable when adapting the palette.

~~~css
:root {
  --canvas: #f5f5f7;
  --surface: #fff;
  --ink: #191b20;
  --muted: #58585f;
  --divider: #dedfe3;
  --control-edge: #777b84;
  --accent: #0057cc;
  --accent-hover: #0047a9;
  --on-accent: #fff;
  --feature: linear-gradient(155deg, #071a46, #2459bf);
  --on-feature: #fff;
  --radius: 0;
  --unit: 4px;
  --gutter: clamp(16px, 3vw, 48px);
  --panel-pad: clamp(16px, 2vw, 28px);
  --body: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
~~~

### Control attention with color

Choose one dominant neutral, one raised surface, primary and secondary ink, one accent family, and one gradient direction. Use the accent for interaction or for a unified feature area. When the main surface is saturated, a near-black page action and white local controls often read more clearly than more blue. For a soft public hero substitute a pale grey-to-blue gradient with dark text. For a monochrome brief keep the same roles in grayscale and omit the gradient when requested.

Use color to encode state only with a label or symbol. Choose semantic success, pending, and error colors in advance. A negative expense can be expected behavior. Reserve error emphasis for a real problem. Check contrast at both gradient stops and beneath each label, including hover. Change the background if text disappears. Avoid text shadows as a rescue.

### Type ladder

Use one well-drawn sans family with a reliable fallback. Add a display face only when it improves the brand voice. Compare x-height, numeral width, weight, and rhythm at actual sizes. For Arabic and English test both scripts, proper direction, punctuation, and mixed currency strings. Let Arabic use natural tracking and adequate line height.

| Role | Size / line height in px | Weight |
| --- | --- | --- |
| Website display | 40–72 / 1.06 times size | 600 |
| App page title | 28–40 / 1.15 times size | 500–600 |
| Headline amount | 28–40 / 1.15 times size | 500 |
| Section heading | 18–22 / 24–30 | 600 |
| App body and controls | 14–16 / 20–24 | 400–500 |
| Website body | 16–20 / 24–32 | 400 |
| Secondary metadata | 12–14 / 16–20 | 400–500 |

Pick one value per role and breakpoint. Set reusable styles in rem or fluid equivalents. Use actual supported weights. Give dense pages a calmer title. Start with regular body, medium controls, semibold headings. Change one emphasis variable at a time. Inspect the page with slightly blurred vision. If every caption competes with the main number, reduce label emphasis.

Use tabular figures and right alignment for comparable numeric columns. Format dates and currencies by locale. Subdue decimals only when exact cents are secondary, preserve contrast and expose the full number as one accessible value. Keep precision equally visible in reconciliation, billing, and entry forms. Keep paragraphs around 55–75 characters wide.

### Spacing and edges

Use 4px for tightly coupled details, 8px for icon-to-label, 12–16px between controls, 16–24px for panel padding, 24–32px between related regions, and 48–96px between major marketing sections. Scale by density. Make the gap within a group smaller than the gap between groups. A field label should sit closer to its own input than the previous field.

Set shared outer gutters and container widths. Start around 1200px for editorial content and 1440px for app overviews. Allow dense tables to use available width. Align chart plot edges, headings, figures, and row content optically. Account for SVG padding and nested containers. Remove compounded padding before introducing offsets.

Prefer space, alignment, then surface tone, then a divider. Add explicit edges for controls that would be difficult to recognize. Use shadows for temporary elevation such as a floating menu. Keep square corners by default across buttons, inputs, menus, drawers, popovers, cards, and chart labels. Preserve inherently circular data points or avatars. Avoid pill navigation, glowing outlines, frosted layers, or decorative badges by default.
