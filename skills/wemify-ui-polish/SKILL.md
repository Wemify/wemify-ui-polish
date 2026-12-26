---
name: wemify-ui-polish
description: Refine a SaaS or web app's existing interface for clarity, visual coherence, accessibility and reliable interactions. Use for UI polish, design QA, dashboard cleanup, landing page refinement and responsive or theme inconsistencies; not for unrelated backend changes.
---

# Wemify UI Polish

Make the interface feel intentional, trustworthy and easy to operate. A redesign is successful when someone can find and complete their task with less effort, without losing useful information or breaking the product.

## Start with the user's job

Identify the primary task on the current screen and the audience. Read the project's design system, neighboring screens and relevant interaction code before proposing a new visual language. For an existing UI, capture a baseline at representative widths if a local preview exists. Use safe demo data and avoid live mutations.

Create a short **interaction contract** for the affected surface: what people can do, what each action affects, when it must be unavailable, and what feedback follows. Include important loading, permission, error, empty and success states. Treat prices, billing, credits, destructive actions, publication and security as product behavior, not styling choices. Do not remove disclosures or change those rules as part of a visual cleanup.

## Choose a focused intervention

- **Navigation and workspace context:** make it obvious where the user is, which workspace or account is active, and what is selected. Keep established navigation conventions.
- **Forms and configuration:** group controls by the decision they support. Use the actual component library, with readable field names, focus indicators, associated errors, current values and understandable disabled states. Avoid inventing custom controls where a shared one works.
- **Lists, tables and dashboards:** make actual records easier to reach and compare. Keep useful filters, status, sorting and history. Move supporting details closer to the record they explain; collapse redundant summaries only if their information remains available.
- **Design system:** derive type scale, spacing, surface depth, borders, radius and color from existing tokens. Fix inconsistencies at the component level where safe, rather than adding one-off overrides. Preserve distinctive brand expression instead of forcing monochrome or one visual style everywhere.
- **Public pages:** arrange the explanation around what the visitor can actually accomplish. Use accurate product examples, a clear next step and verified claims. Retain material limitations and pricing details.
- **Long-running tasks:** keep a usable status while work is pending, including failure/recovery and output availability. Avoid inventing completion or progress values. Do not make a visual animation imply that a real operation happened.

For each proposed change, connect a visible problem to a specific user benefit. Prefer the smallest cohesive set of changes that solves it. Decorative changes are fine when they support the brand or comprehension, but avoid compensating for weak structure with more effects.

## Build and verify

1. Preserve the interaction contract and project-owned content. Change shared primitives only after checking their consumers; isolate changes otherwise.
2. Run the existing type, lint, test and build checks relevant to the surface. Keep existing API contracts, access controls and plan rules unchanged unless the user separately requested those changes.
3. Render the affected views in a local or authorized test environment. Compare before and after at desktop and mobile widths; check light and dark themes where supported. Look for overflow, clipping, uneven alignment, layout movement, untranslated content and awkward wrapping. Inspect focus, keyboard navigation, disabled states and contrast.
4. Exercise critical interactions with fixtures or read-only checks: menu open/close, selecting and filtering, editing, validation and navigating between states. Never make a real purchase, publish a real post or perform a destructive action just to test a redesign.
5. For shared UI, verify representative neighboring views as well. If a browser or test environment is unavailable, state what remains unverified instead of claiming visual or functional checks passed.

## Handoff

Show the meaningful improvement, ideally with comparable screenshots using the same view and data. Report what changed, what behavior was preserved, checks passed and any outstanding issues. Distinguish a local preview from an actual deployment. Do not publish, deploy or change account settings unless authorized for that action.

When a requested visual change would hide a necessary affordance or disclosure, keep it and propose a clearer presentation. Finish when the user's goal and the verification scope are met; do not broaden into a full redesign without need.
