# Weekly Meal Planner — Cowork plugin

Six Claude skills that pair with a [Notion template](#) to run a household's weekly meal-planning workflow end-to-end:

- **plan-week** — walks through breakfasts, protein math, dinner picks, and assigns days
- **swap-meal** — mid-week reshuffles ("swap Wednesday and Friday") and last-minute alternatives
- **shopping-list** — aggregates ingredients from this week's planned recipes into the Shopping List database
- **extract-recipe** — saves a new recipe from a URL (or paste, or dictation) using Claude in Chrome — never WebFetch
- **save-preferences** — parses your household's Preferences page into a cache other skills read
- **log-cooking** — records what you actually cooked, drives the rotation hint and rollups

## Install

This repo is a **plugin marketplace**. Add it once, then install the plugin from it.

**In Cowork:**

1. In the left sidebar, click **Connectors** (the install path is buried under here, not under Customize).
2. Click **Manage connectors**.
3. Click **Add a personal plugin**.
4. Choose **Add marketplace from GitHub** and enter: `sambt94/weekly-meal-planner-skills`
5. Once the marketplace is added, install the **weekly-meal-planner** plugin from it.

**In Claude Code:**

```
/plugin marketplace add sambt94/weekly-meal-planner-skills
/plugin install weekly-meal-planner@weekly-meal-planner
```

Plus you'll need:

1. The **Weekly Meal Planner Notion template** (link TBD — duplicate it into your workspace)
2. The **Notion connector** in Cowork (Customize → Connectors → Notion → Connect to your workspace)
3. The **Claude in Chrome extension** (for the extract-recipe skill — install from Chrome Web Store, then click the toolbar icon to activate)

The Notion template's Setup guide page walks through this in 10 minutes.

## How to use

Once installed, just talk to Claude:

- _"Plan this week. High protein, mostly vegetarian, nothing over 35 minutes."_
- _"Build my shopping list."_
- _"Save this recipe: <URL>"_
- _"Swap Wednesday and Friday."_
- _"I cooked the curry tonight."_
- _"Refresh my preferences."_

See the **How to use with Claude** page in your Notion template for the full workflow guide.

## Design notes

- **No hosted infrastructure.** Your Notion is the only state. No backend, no MCP server, no LLM service to host — your Claude does the agentic loop, your Notion stores the data, your Chrome runs the extraction.
- **Workspace-portable.** Skills resolve all databases and pages by name at runtime, so they work in any duplicated copy of the template without configuration.
- **No LLM paraphrasing of recipe sources.** The extract-recipe skill drives Claude in Chrome to read the page directly — fabricated recipes are the v1 lesson we never want to repeat.
- **Protein-only nutrition for v1.** Calorie/macro tracking is v1.5+ if there's appetite.

## License

MIT — see [LICENSE](./LICENSE).
