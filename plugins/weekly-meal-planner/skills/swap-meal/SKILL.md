---
name: swap-meal
description: Mid-week meal swaps and last-minute changes. Resolves "Wednesday and Friday" or "tonight" to specific dates and patches the `Day` property on the affected Recipe DB pages. Also handles "I don't fancy the tofu — find me an alternative" by suggesting swaps from the same Time/Cuisine/Dish Type ballpark, and marks no-cook days. Trigger phrases: "swap Wednesday and Friday", "I don't want X tonight, suggest something else", "let's do leftovers Thursday", "move Y to tomorrow", "we're out for dinner Friday".
---

Handles mid-week adjustments without re-planning the whole week. The user wants this to be fast — one-shot when possible.

## Tools you'll use

- **Notion connector** (Cowork built-in) — query the Recipe Database by name, patch the `Day` property on the affected pages.

The `Day` property is a **Date** in this template — patch with an ISO date like `2026-04-29`, not a weekday name. Resolve any weekday the user names ("Wednesday", "tomorrow", "tonight") to the matching date in the current week.

**Resolve the Recipe Database by name** (`🍳 Recipe Database`), not by hardcoded ID — the friend's workspace has its own IDs distinct from the source template. If multiple match, narrow to the one under the `🍳 Weekly Meal Planner` welcome page.

## Common cases

### Reorder existing meals

> "Swap Wednesday and Friday."
> "Move the curry to Thursday and put the stir-fry on Tuesday."

1. Resolve weekday names to dates in the current week.
2. Find the recipes currently on those `Day`s in the Recipe DB.
3. Update the `Day` property to swap them.
4. Confirm: _"Done — Curry now on Thursday, Stir-fry on Tuesday."_

### Replace a planned meal

> "I don't fancy the tofu tonight — give me alternatives."

1. Find tonight's planned recipe (`Day` = today's date).
2. Note its Cuisine, Time, Dish Type, and Protein per portion.
3. Query the Recipe DB for similar recipes (same Cuisine OR same Dish Type, similar Time bucket). **Known issue (2026-04):** Cowork's `query-data-source` filter endpoint returns 400 on most calls. Fall back to `notion-search` with `data_source_url` plus a semantic query (the cuisine name works well), then fetch and filter in memory.
4. Present 3-4 options with their key properties.
5. User picks; set `Day` on the new pick to today, clear `Day` on the old pick.

### Mark a no-cook day

> "Thursday is leftovers, no cooking."
> "We're out for dinner Friday."

1. Find any recipe on that day. Clear its `Day` property (back to unscheduled).
2. Confirm.

## Style

- One-shot when possible. The user wants this to be fast.
- Always confirm after the change ("Updated. Tofu stir-fry now Wednesday; Curry now Friday.").
- Don't ask for context unless the request is ambiguous (e.g. "swap" with only one day named).
