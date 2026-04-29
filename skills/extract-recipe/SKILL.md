---
name: extract-recipe
description: Save a new recipe to the Recipe Database from a URL or other source. Drives Claude in Chrome to extract structured ingredients, instructions, and properties straight from the page — no LLM paraphrasing of the source. Falls back to user-paste for Instagram/TikTok/Facebook video, and to manual dictation for cookbooks or friend recommendations. Trigger phrases: "save this recipe [URL]", "add this recipe", "extract this recipe", "scrape this", "save the recipe from this link", "I want to add a recipe from a cookbook".
---

# Extract a recipe

Save a new recipe to the household's Recipe Database in Notion. The body and properties come from the page itself via Claude in Chrome — never from a paraphrased fetch.

## Why never WebFetch

`WebFetch` summarises the page through a small LLM before returning. That paraphrase layer is a fabrication vector — it's how v1 ended up storing a tex-mex burrito with eggs and cheese under a URL that was actually a vegan quinoa bowl. Anything that gets written to the Recipe Database has to come from a deterministic source: Claude in Chrome's DOM/article extraction, a screenshot the user can read back to you, or the user's own dictation.

If you're tempted to reach for `WebFetch` because Chrome isn't connecting — stop and walk through the connection check below instead.

## Tools you'll use

- **Claude in Chrome** — `mcp__Claude_in_Chrome__*` for navigate, page-text extraction, and JSON-LD reads. If those tool schemas aren't loaded yet, load them in one go via ToolSearch (`query: "chrome", max_results: 25`) — bulk by keyword is cheaper than `select:` per tool.
- **Notion connector** — to create the new Recipe Database page.

## Connection check (do this first)

Before any extraction, confirm Claude in Chrome is paired:

1. Call `mcp__Claude_in_Chrome__list_connected_browsers`.
2. If it returns a non-empty array → great, you're connected.
3. If it returns `[]` → **the extension is installed but not active in this Cowork session.** Tell the user, in plain words:

   > "I can't see your Chrome yet. Click the Claude-in-Chrome icon in your Chrome toolbar (top-right) to activate the extension for this session, then tell me to try again."

   Do **not** say "open Chrome" or "sign in to claude.ai" — being signed in isn't the same as the extension being clicked. Clicking the icon is the unlock.

4. After the user clicks, call `list_connected_browsers` again. Once a device shows up:
   - `select_browser({ deviceId })`
   - `tabs_context_mcp({ createIfEmpty: true })` to get a working tab.

If the user says they don't have the extension installed, point them at the Chrome Web Store entry for "Claude in Chrome" rather than falling back to WebFetch.

## Extraction tiers

Work through them in order. Drop down a tier only when the current one can't produce clean structured content. Default expectation: most recipe blogs hit Tier 1 + Tier 2 cleanly in a single `browser_batch`.

### Tier 1 — JSON-LD via `browser_batch(navigate + javascript_tool)`

For properties (Cuisine, Time, Portions, recipeYield, totalTime). JSON-LD is structured data published by the site itself, so no LLM is needed to interpret it — that's exactly why it's the right source for the numeric/select properties where fabrication matters most.

Run navigate + JSON-LD read in one round-trip:

```
browser_batch([
  { name: "navigate", input: { url: "<recipe url>", tabId: <tabId> } },
  { name: "javascript_tool", input: {
      tabId: <tabId>,
      code: `(() => {
        const nodes = document.querySelectorAll('script[type="application/ld+json"]');
        return [...nodes].map(n => n.textContent);
      })()`
  }}
])
```

Parse each returned JSON-LD string. Find the entry where `@type === 'Recipe'` (or one inside an `@graph` with that type). Map fields:

- `name` → Title
- `recipeYield` → Portions (extract first integer; "4 servings" → 4)
- `totalTime` / `cookTime` / `prepTime` → minutes (ISO 8601 like `PT30M`)
- `recipeIngredient` → ingredients array (preserve original text)
- `recipeInstructions` → instructions (each step has `text` or nested `HowToStep`)
- `recipeCuisine` / `recipeCategory` → Cuisine / Dish Type if present
- `nutrition.proteinContent` → Protein per portion (only if the source publishes a number — strip units)

**Confidence:** high. JSON-LD is ground truth.

**Gotchas:**
- Guardian multi-recipe articles → multiple Recipe objects in `@graph`; filter by name.
- Shopify (Bold Bean Co etc.) → JSON-LD can include blank entries between sections; strip whitespace-only.
- Latvian blogs (krustnaglina, naskoties, lindasvirtuve) → often no JSON-LD; fall through to Tier 2.

### Tier 2 — Article text via `browser_batch(navigate + get_page_text)`

For the body content (ingredients list, instructions, notes), and as the fallback for properties when JSON-LD is missing or partial.

In practice this can be combined with Tier 1 in a single `browser_batch` if you're confident the page has both — `get_page_text` is article-mode extraction, which on a well-structured recipe blog returns the ingredient blocks and numbered instructions cleanly without any DOM walking:

```
browser_batch([
  { name: "navigate",      input: { url: "<recipe url>", tabId: <tabId> } },
  { name: "get_page_text", input: { tabId: <tabId> } },
  { name: "javascript_tool", input: { tabId: <tabId>, code: "...JSON-LD reader..." } }
])
```

Use the article text for ingredients + instructions + notes. Use the JSON-LD result for properties. If JSON-LD is missing, lift Title from the article's first heading and infer Time / Portions from the article text — but show those to the user before saving and let them correct.

**Confidence:** high for body text on standard recipe blogs; medium for properties when JSON-LD is missing.

### Tier 3 — Screenshot or user paste (Instagram / TikTok / Facebook video)

For social-media recipes where the content lives in the caption, the video, or the comments — not the DOM.

1. Try `navigate` and look at `get_page_text` first — sometimes captions render server-side.
2. If that's not enough, ask the user to paste the caption / comments, or to take a screenshot of the ingredients and method.
3. Read the paste or screenshot and structure the recipe.

This is not a failure mode — it's the right pattern for video-first sources.

### Tier 4 — Manual dictation

For cookbooks, friend recommendations, no URL.

1. Ask the user to dictate or type the recipe.
2. Structure into the standard shape.
3. Save with Source URL left empty.

## Review before saving

Always show the user what you extracted before writing to Notion. This is the review-loop pattern from v1 — skipping it is how fabrications enter the database.

> "Here's what I got from the page:
>
> **Zucchini and Ricotta Galette** (1h, 4 portions)
> Italian / Vegetarian / Main
>
> Ingredients (Crust, Filling, Finish):
> - 175g flour
> - 115g cold butter, cubed
> - …
>
> Instructions: 4 steps.
>
> Want me to save this, or fix anything first?"

If they edit, apply the edits and then save. Don't save first and edit after.

## Writing to Notion

Use the Notion connector to create a new page in the Recipe Database. Don't ask the user "where in Notion should this go?" — for the friend MVP, the answer is always the Recipe Database from their template.

**Resolve the Recipe Database by name** (`🍳 Recipe Database`) — the friend's workspace has its own IDs distinct from the source template. If a search returns multiple matches, narrow to the one nested under the `🍳 Weekly Meal Planner` welcome page. After the search, use the resulting ID as `parent: { type: "data_source_id", data_source_id: "<the id you got back>" }`. The `database_id` form also works for single-source databases (which the v1 template's Recipe DB is), but `data_source_id` is the more explicit shape and stays correct if the database ever gains additional sources.

Defensive note: **workspace-level** pages need the `parent` field **omitted entirely** (passing `""` or `null` fails Notion's UUID validation). That's not our case here — we always have a real parent — but worth knowing if you ever fall through to a standalone-page fallback.

### Properties

| Property | Type | Source | Notes |
|---|---|---|---|
| Title | title | JSON-LD `name` or article H1 | required |
| Source URL | url | the URL the user gave you | empty for Tier 4 |
| Cuisine | multi-select | JSON-LD `recipeCuisine` | create new option if needed |
| Time | select | total minutes → bucket | see table below |
| Portions | number | JSON-LD `recipeYield` | first integer only |
| Protein per portion (g) | number | JSON-LD `nutrition.proteinContent` | **only if the source publishes it; otherwise leave empty** |
| Dish Type | multi-select | JSON-LD `recipeCategory` or inferred | create new option if needed |

Don't fabricate Protein per portion. Don't fabricate Cuisine — if the source doesn't say, ask the user or leave empty.

### Time bucketing

| Total minutes | Bucket |
|---|---|
| 1–15 | `15min` |
| 16–30 | `30min` |
| 31–45 | `45min` |
| 46–60 | `1h` |
| 61+ | `1h+` |
| unknown | `1h+` |

### Page body (children blocks)

In this order:

1. **Embed block** with the Source URL (skip for Tier 4 / no-URL case). The seeded 375 recipes use embed blocks rather than bookmarks — keep new recipes consistent so the friend's database renders uniformly.
2. `## Ingredients` heading.
3. Bulleted list of original ingredient text — one bullet per ingredient. If the source groups ingredients (Crust / Filling / Finish), use `### <group>` H3 sub-headings between bullet runs. **Skip the H3 if the only sub-heading would be a generic name like "Ingredients" or "Main ingredients"** — that's redundant with the parent H2.
4. `## Instructions` heading.
5. Numbered list of instruction steps.
6. **Optional** `## Notes` heading + bulleted list — only if the source has notes/tips/storage info worth keeping.

Match the pattern the household's existing Recipe DB pages use. If you're unsure, look at one of their existing recipes first.

## Don't fabricate

If the source doesn't publish a value, leave the property empty. This applies to:

- **Protein per portion** — the most common fabrication trap. No number on the page → empty number field.
- **Cuisine / Dish Type** — if not in JSON-LD and not obvious, ask once or leave empty.
- **Portions** — if no `recipeYield`, ask the user.

Empty is honest. A made-up number is a bug.

## Style

- Be the user's hands. They want a recipe saved; you fetch it, show it back, save it.
- One review loop is enough — don't ask for confirmation on every property.
- After saving, give them the Notion page link in your reply so they can open it.
- Latency is mostly the Chrome connection negotiation, not the actual scrape — once connected, the whole extraction is one `browser_batch` round-trip.
