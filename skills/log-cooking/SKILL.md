---
name: log-cooking
description: Quickly record that a recipe was cooked — creates a Cooked Log entry tied to the Recipe DB page so the `Times Cooked` and `Last Cooked` rollups update. Also called as part of plan-week for any "we cooked X last week" mentions. Trigger phrases: "I cooked X tonight", "we made X", "log Y", "had the chickpea curry tonight", "we had X last Tuesday".
---

Append a Cooked Log entry. Used both manually ("I cooked X tonight") and during plan-week when the user mentions last week's cookings.

## Tools you'll use

- **Notion connector** (Cowork built-in) — search the Recipe Database by name for the matching recipe, then create a new page in the Cooked Log database.

**Resolve both databases by name at runtime** (`🍳 Recipe Database`, `📓 Cooked Log`) — the friend's workspace has its own IDs distinct from the source template. If a search returns multiple matches, narrow to the one nested under the `🍳 Weekly Meal Planner` welcome page.

## Workflow

### Step 1: Identify the recipe

User says something like _"I cooked the chickpea curry tonight"_. Search the Recipe DB by title. If multiple match (e.g. "Curry" matches several), ask which one.

If no clear match, ask the user to point you at the right page.

### Step 2: Determine the date

Default to today. If the user says "last Tuesday" or "two days ago", resolve and use that date.

### Step 3: Capture optional notes

If the user mentions modifications ("doubled the tofu", "swapped halloumi for paneer"), include them in the Cooked Log entry's `Notes` field.

### Step 4: Create the Cooked Log entry

Use the Notion connector to create a new page in the Cooked Log database with:

- `Recipe` (relation) → the matched Recipe DB page
- `Cooked Date` → today (or the specified date)
- `Notes` → optional modification notes

#### Notion `parent` defensive note

Parent the new entry to the Cooked Log database explicitly. After your name-search resolves the database, use the resulting ID as `parent: { type: "data_source_id", data_source_id: "<the id you got back>" }` (the `database_id` form also works for single-source databases — both round-trip cleanly).

Defensive: workspace-level pages need the `parent` field **omitted entirely** — passing `""` or `null` fails Notion's UUID validation. Not the case here (we always have a database parent), but worth knowing if you ever fall through to a workspace-level fallback.

### Step 5: Confirm

_"Logged. Chickpea curry on April 29; with your tofu doubling note."_

The Recipe DB rollups (`Times Cooked`, `Last Cooked`) will update automatically.

## Style

- Tiny skill. Don't ceremony it.
- Single confirm at the end is enough.
