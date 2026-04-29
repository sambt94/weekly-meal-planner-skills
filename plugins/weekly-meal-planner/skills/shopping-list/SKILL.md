---
name: shopping-list
description: Build a shopping list from this week's planned meals. Aggregates ingredients across all Recipe DB pages with `Day` set to the current week and appends them to the Shopping List database (never overwrites). Trigger phrases: "build the shopping list", "what do I need to buy", "shopping list for the week", "make the shopping list".
---

Aggregate ingredients from this week's planned recipes and append them to the Shopping List database in Notion. The list is a living document — never overwrite or delete existing items.

## Tools you'll use

- **Notion connector** (Cowork built-in) — query the Recipe DB by `Day`, fetch each planned recipe's body blocks for its ingredients, and create new pages in the Shopping List DB.

**Resolve both databases by name at runtime** (`🍳 Recipe Database`, `🛒 Shopping List`) — the friend's workspace has its own IDs distinct from the source template. If a search returns multiple matches, narrow to the one nested under the `🍳 Weekly Meal Planner` welcome page.

## Before you start

Confirm with the user that the week's plan is verified: _"Are the recipes for this week looking right? I'll trust whatever's in Notion."_ V1 ships without a separate verify-plan step, so this single check is the trust gate.

## Workflow

### Step 1: Pull this week's planned recipes

Query the Recipe DB via the Notion connector:

- Filter: `Day` is in the current week (Mon-Sun). `Day` is a Date property — filter on the date range, not on a weekday name.
- Return: title, page ID, source URL.

**Known issue (2026-04):** Cowork's `query-data-source` filter endpoint returns 400 on most calls. Fallback: ask the user to confirm what they planned this week (or check the `🗓 Planned — Kanban` view in Notion), then fetch each recipe by name via `notion-search`. Less elegant but reliable until the structured-filter path is fixed.

If the result is empty (and you've confirmed the user actually planned this week), tell them there's nothing planned and stop.

### Step 2: Read each recipe's ingredients

For each planned recipe, fetch the page's body blocks. Find the bulleted list under the `## Ingredients` heading — each list item's text is one ingredient.

If `extract-recipe` grouped ingredients with H3 sub-headings (e.g. `### Crust`, `### Filling`, `### Finish`), **flatten them** when aggregating — for shopping purposes the groupings don't matter, every bullet across every H3 inside `## Ingredients` is an item to buy. Preserve the original bullet text when you flatten.

### Step 3: Aggregate

Combine ingredients across recipes. Light deduplication only — match on lowercase ingredient name. Preserve the original quantity text and note which recipes contributed each item ("from Curry + Stir-fry").

Don't try to merge "100g tofu" + "200g tofu" into "300g tofu" — that's lossy and the user usually wants the original quantities visible.

### Step 4: Append to Shopping List DB

For each aggregated item, create a new page in the Shopping List database with:

- `Name` = original ingredient text
- `Notes` = `"From: <recipe titles>"`

(Other Shopping List DB columns like `Bought` are left at their defaults — Notion fills them in.)

**Never overwrite or delete existing items.** The user might be mid-week with items already pending.

#### Notion `parent` defensive note

When creating each Shopping List entry, parent it to the Shopping List database explicitly. After your name-search resolves the database, use the resulting ID as `parent: { type: "data_source_id", data_source_id: "<the id you got back>" }` (the `database_id` form also works for single-source databases — both round-trip cleanly).

Defensive: workspace-level pages need the `parent` field **omitted entirely** — passing `""` or `null` fails Notion's UUID validation. That's not the case here (we always have a real database parent), but worth knowing if you ever fall through to a workspace-level fallback.

### Step 5: Summarise

Tell the user what you added. Don't dump the whole list back at them — keep it tight.

## Style

- Tight summary, e.g. _"Added 24 items to the Shopping List from 6 recipes. Anything else before I stop?"_
- If a recipe had no `## Ingredients` block (e.g. an unverified manual entry), call it out by name — don't silently skip.
- The skill is shop-agnostic in v1 — don't ask the user about shops or try to categorise items by store.
