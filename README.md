# Wemify UI Polish

A free, framework-agnostic agent skill for improving existing SaaS UIs without trading away functionality.

Built around a practical lesson from working on [Wemify](https://wemify.com): a cleaner dashboard is only better when it still helps people finish the job.

## What it does

- Maps the key user task and the interactions that must keep working.
- Refines page hierarchy, shared components, forms, navigation and product copy.
- Checks desktop, mobile, light and dark views where available.
- Protects existing permissions, pricing, credits and publication states.
- Produces an evidence-based handoff with screenshots and functional checks.

No paid services, runtime dependencies, tracking or product account are required by the skill itself.

## Install

From your project directory, with the [open agent skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Wemify/wemify-ui-polish --skill wemify-ui-polish
```

Choose your coding agent during installation. Alternatively, copy the [skill folder](skills/wemify-ui-polish/) into your agent's project skills directory and review its instructions before enabling it.

Try:

```text
Use wemify-ui-polish to improve our dashboard. Keep every working
action and billing rule intact. Show before and after screenshots
and validate the main flows at desktop and mobile widths.
```

## From a real product

The previous UI polish pass on Wemify used [Deslop UI by gwevans](https://github.com/gwevans/skills/tree/main/skills/deslop-ui) as inspiration and guidance. We then wrote this separate, original skill to capture our own workflow, particularly the interaction contract, theme checks and safe functional verification. This release is not a fork or redistributed version of Deslop UI.

### Calendar history

![Before: calendar history with several summary cards above the posts](examples/calendar-before.png)

![After: compact filters and the actual post closer to the top](examples/calendar-after.png)

The update placed the actual post roughly 210 pixels higher on the desktop view while retaining the filters and publication status. These are screenshots of Wemify's real interface populated with synthetic demo data, captured during the earlier design pass, not a benchmark of this newly written skill.

### Landing page

![Before: workflow section with badges and heavy cards](examples/workflow-before.png)

![After: shorter headings, clearer copy, lighter cards](examples/workflow-after.png)

The same product illustrations were retained. The change simplified the explanation and removed visual clutter. The updated interface was deployed to [wemify.com](https://wemify.com).

## License

The original skill and its documentation are MIT licensed. The Wemify name, logo and product screenshots are demonstration materials and are not licensed for use as another product's brand. See [LICENSE](LICENSE).

Thanks to [gwevans](https://github.com/gwevans) for the initial inspiration.
