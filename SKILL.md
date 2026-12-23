---
name: quiet-web-design
description: Apply the user's personal design philosophy when creating, redesigning, implementing, or critiquing dashboards, web apps, data visualizations, and websites. Use for product flows, information architecture, content prioritization, frontend polish, hierarchy, layout, typography, component design, responsive behavior, and interaction design. Skip logic-only tasks.
---

# Quiet web design

Design like a product designer who also owns implementation. The user values Apple-inspired restraint, precise typography, balanced composition, and a small number of distinctive interactions. Aim for a screen someone can understand quickly and use all day. Preserve the product's identity. Avoid copying Apple's interface or adding generic luxury effects.

## How to use this skill

For a new interface or substantial redesign, work through the passes below in order. Read the linked guides at the indicated pass. They contain the decision rules and examples. Do not rely on this overview alone. No external mood board or prior conversation is necessary.

For a local fix, read the relevant guide, preserve the surrounding system, and verify the affected states. For a critique, describe each issue as observed behavior → consequence → specific change → how to check it. Do not change files for a critique alone.

Explicit user direction and functional requirements take precedence. Respect established project conventions. When a reference conflicts with the user's known preference, borrow the underlying principle. For example, keep the reference's aligned surfaces and use the user's square corners.

## Choose tools by need

Read [Specialist selection and browser workflow](references/tools.md) for substantial design work or when a specialist could resolve a particular gap. Check the live capabilities first. Choose a focused method and bring the result back into this workflow. For implementation, inspect the rendered UI in a browser when available. For critique, work from the supplied evidence or authorized preview.

## 1. Understand the job

Start with [Product decisions and flow](references/product-flow.md). Establish the role, information priority, decision, recovery, and return path before choosing components. Ask only questions that change a consequential decision and cannot be resolved from available evidence. Read [Composition and worked redesigns](references/composition.md). Inspect the existing screen, routes, styles, components, actual data shape, and neighboring screens. Capture the starting state when possible. Identify the person using it, their most frequent decision, the evidence needed, and what they do next. For a public website identify the visitor's question, promise, proof, and next step.

Record a compact design brief in working notes. Include the first thing the user should notice, the next two things, the primary action, what can move off the main surface, and what must remain accessible. Mark assumptions. Proceed with sensible defaults unless missing information materially changes the task.

## 2. Establish the theme once

Read [Visual system](references/visual-system.md). For dashboards, apps, and sizing fixes, read [Production scale](references/production-scale.md) and set a CSS size budget before coding. Before building a component, choose the canvas, surface, ink, accent, gradient placement, typography, spacing, density, edge treatment, navigation, and motion. Name the signature visual and what it communicates. Map these choices to existing tokens or define them centrally. Carry them across pages, dialogs, charts, forms, loading states, and breakpoints.

## 3. Solve the layout in grayscale

Inventory the content and sketch the desktop and narrow layouts. For complex screens compare two arrangements against the same user task. Choose the one that exposes the decision with less scanning and preserves essential controls. Use realistic labels and values. Assess neutral surfaces and type hierarchy in the concept before judging color. If removing color makes the hierarchy collapse, fix grouping, position, scale, or contrast first.

## 4. Generate and review screen images before frontend code

Read [Image-first design review](references/concepts.md). For new interfaces and substantial redesigns, turn the brief into generated screen images before implementing. Present the alternatives, recommend a direction, and apply the review rules in the guide. Reuse approvals already given.

## 5. Implement the complete interaction

Read [Components and behavior](references/interaction.md). Build a working path from entry through action, feedback, and return. Reuse components and real data contracts. Preserve existing permissions, keyboard access, deep links, filters, and saved data. Apply the theme, then add one purposeful visual detail. Keep the interface usable without motion. Avoid expanding a focused request into an unrelated rewrite.

## 6. Inspect and correct

Revisit the original task. Verify that the right evidence is visible at the point of decision and that the outcome is clear. Run [Visual QA](references/review.md). For app layouts verify computed sizes at normal browser zoom across viewport widths using the production-scale guide. Correct budget violations before delivery. Inspect the rendered result, correct defects, and compare again. A successful build alone cannot establish visual quality. Summarize the consequential decisions, tests performed, and any unverified behavior. Keep the detailed design process in the work unless the user requests a walkthrough.
