# Production scale for dashboards and web apps

## Interpret a reference before coding

Translate its hierarchy, alignment, component relationships, and visual emphasis into a working interface. Generated image dimensions are raster pixels with no reliable browser scale. Never use the image width as a CSS viewport by default. For a real capture, establish the viewport and device pixel ratio from browser measurements where possible. A 3024 × 1702 capture at DPR 2 can represent 1512 × 851 CSS pixels. Browser zoom, OS scaling, and capture resizing can also affect the relationship. Do not infer a user's zoom from DPR alone.

Choose a density budget around the task. At a typical laptop height, identify what should be visible before scrolling, including the evidence and next action. Use a realistic populated state, long labels and an alert. Preserve the user's approved browser preview over a generated mockup when scales conflict. Apply website display typography only to editorial or marketing surfaces.

## Choose stable dimensions

For a monitoring dashboard at default browser settings, start with these CSS pixel targets. Use the project's established system or an explicit accessibility requirement when it differs.

| Role | Starting value |
| --- | --- |
| Header height / wordmark | 60 / 22 |
| Navigation, controls, data rows, explanatory copy | 15 (usually 14–16) |
| Metadata | 13 (usually 12–14) |
| Page title / project title / section title | 34 / 26 / 20 |
| Main status headline | 30 |
| Row height / tabs / controls | 44 / 46 / 44 |
| Status surface | About 144 high with short content, grows for wrapping |
| Sidebar / content shell | 220–280 wide / 1320 max for an overview |

Keep the root at the user's default. Use rem tokens for typography, with bounded local changes for headings. Let the grid, margins, column count, and available data area absorb changes in viewport width. Avoid a viewport-scaled root, global zoom, transform scaling, and scaling the whole UI to match an image. Give extra space to usable content. On narrow screens reflow panels, preserve readable numbers and touch areas, and allow text to wrap.

## Verify in a real browser before delivery

1. Use a clean browser context at default zoom. Record innerWidth, innerHeight, devicePixelRatio, and visualViewport.scale. The last value helps detect pinch zoom and cannot establish desktop zoom on its own. Capture at CSS scale when possible. Never change the user's zoom to make the app look correct.
2. Wait for fonts and representative content. Measure computed font-size and line-height and bounding rectangles for the page title, navigation, body or row, status heading, metadata, header, sidebar and main panel. Inspect sizes on the rendered elements, including inherited rules and breakpoint overrides.
3. Repeat at the user's viewport when known, a laptop such as 1366 × 768, a wide desktop such as 1920 × 1080, and mobile. Check the same task across widths. Desktop row text should remain stable. Flag unexpected changes and role sizes outside the chosen budget. Check the first visible rows, wrapping, clipping, and horizontal overflow. Test browser enlargement separately for accessibility.
4. If the design feels magnified, inspect root sizing, rem multipliers, typography, padding, and component heights together. Fix shared rules, then measure again. When adopting a temporary browser preview, reload cleanly without injected styles and compare the permanent result at the same viewport, DPR, route, state, and zoom.
5. Report actual measurements for scale-related work and any unverified constraints. A thumbnail comparison or a passing build alone does not verify production scale.
