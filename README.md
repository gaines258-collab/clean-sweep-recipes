# Clean Sweep — recipe feed

Public recipe file for the Clean Sweep app. The app downloads
[`recipes.json`](recipes.json) at launch and merges anything valid into its
meal planner, so **new recipes reach installed apps without a rebuild or a
store resubmission**.

This repo is public only because the app must be able to read the file without
credentials. It contains recipe text and nothing else.

## Adding a recipe

Edit `recipes.json` and commit. Installed apps pick it up on next launch.

```json
{
  "id": "f7",
  "s": "d",
  "n": "Recipe name",
  "t": 25,
  "ing": [["chickenbreast", 160], ["broccoli", 120], ["oliveoil", 12]],
  "steps": ["First step.", "Second step."]
}
```

| Field | Meaning |
|---|---|
| `id` | unique, letters/digits/dash/underscore, max 40 chars |
| `s` | slot — `b` breakfast, `l` lunch, `d` dinner |
| `n` | display name, max 80 chars |
| `t` | active minutes |
| `ing` | `[catalog_id, grams_per_serving]` pairs, max 20 |
| `steps` | 1–12 short instructions |

## The one rule that matters

**Every `catalog_id` must exist in the app's product catalog.** The app scores,
prices and shops for a recipe using its own catalog data, so a recipe naming an
unknown ingredient can't be costed or turned into a shopping list — the app
discards it whole. Ingredients that don't clear the clean-score threshold are
rejected the same way.

The app also treats this file as untrusted input: text is stripped of markup,
quantities are bounds-checked, and a malformed entry is skipped without
affecting the rest.
