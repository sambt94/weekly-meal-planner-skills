---
name: save-preferences
description: Read the household's Preferences page in Notion, parse the structured headings (Members, Breakfast rotation, Notes), and write a structured cache to `household.memory.md` for other skills to use. Auto-triggered by other skills when the cache is empty. Re-run on demand after the user edits the page. Trigger phrases: "save my preferences", "refresh my preferences", "I updated my preferences", "reload preferences".
---

Parse the household's Preferences page in Notion and cache it to `household.memory.md` so other skills can read household context without round-tripping to Notion every time.

## Tools you'll use

- **Notion connector** (Cowork built-in) — search for the Preferences page, fetch its body blocks.
- **`household.memory.md`** in this plugin folder — the cache file you write to.

## When this triggers

- Auto-called by other skills (e.g. plan-week, shopping-list) if `household.memory.md` is empty.
- User says: "save my preferences", "refresh my preferences", "I updated my preferences".

## Workflow

### Step 1: Find the Preferences page

Search the user's connected Notion workspace for a page titled `⚙️ Preferences` (the v1 friend template ships with the gear emoji prefix). If the user has stripped the emoji and the search misses, fall back to plain `Preferences`. If multiple still match, narrow to the one nested under the `🍳 Weekly Meal Planner` welcome page tree; if that still ties, ask the user which one.

**Always resolve by name.** Page IDs differ per friend's workspace because each household duplicates the template into their own Notion. Don't hardcode IDs — search every time.

### Step 2: Read the page body

Fetch the page's blocks. Walk them looking for `## ` headings: **Members**, **Breakfast rotation**, **Notes** (and any custom headings the user added). The v1 template only ships these three sections — there is no Shops section.

### Step 3: Parse

For each section, parse the bullets/paragraphs underneath:

**Members** — each bullet is one member. Look for `Name — <attributes>`. Extract:

- `name`
- `protein_target_g` (if "120g protein/day" or "target: 120g")
- `diet` (vegetarian / vegan / omnivore / pescatarian)
- `notes` (free text)

**Breakfast rotation** — each bullet is `Day: description`. Extract a dict keyed by lowercase weekday.

**Notes** — preserve as free text.

If the user has added a custom heading (e.g. `## Protein strategy`), capture its bullets verbatim under a matching block name in the cache. Be lenient with input, strict with output structure.

### Step 4: Write to `household.memory.md`

Replace everything between `<!-- prefs-start -->` and `<!-- prefs-end -->` with a structured block:

```markdown
<!-- prefs-start -->
## Members

- name: Sam
  protein_target_g: 120
  diet: omnivore
  notes: Iron from red meat important.
- name: Arta
  protein_target_g: null
  diet: vegetarian

## Breakfast rotation

monday: Scrambled eggs + chorizo
tuesday: Greek yogurt + berries
wednesday: ...

## Notes

Thursday is tennis night — usually leftovers. Sunday is batch-prep day for the bolognese.
<!-- prefs-end -->
```

### Step 5: Confirm

Tell the user what you parsed and ask if anything looks wrong.

## Style

- Parse is best-effort. If a section is missing, skip it; don't error.
- If a member has a non-standard attribute, drop it into `notes` rather than failing.
- The point is to be lenient with input and strict with output structure.
