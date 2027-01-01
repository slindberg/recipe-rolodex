# Recipe Rolodex

A small, growing collection of home recipes, built for cooking from a phone propped next to the stove.

**Site:** https://slindberg.github.io/recipe-rolodex/

The page is a single column with large type: a gallery of cards, then a full-screen cook view with ingredients, then numbered steps. You can search by title or ingredient, and filter by mains, sides, sauces, ≤30 minutes, or freezes. Several categories together show all of them; the other filters narrow the list. Every recipe has its own link (`#slug`), and the screen stays awake while a recipe is open.

The cook view can scale a recipe from ¼× to 4×. Ingredient amounts, servings, and total protein change (protein per serving doesn't), and amounts that changed turn slightly darker (lighter in dark mode). A cup amount that drops below ¼ cup is shown in tablespoons. Amounts with no number in them ("to taste", "pinch") stay as written, and so do the steps, which say they're written for 1×. The chosen scale lasts until the tab closes, so a reload mid-cook keeps it.

## How it's built

- **Recipes:** `recipes/*.json`, one per recipe. These are the canonical data.
- **Page:** `index.html`, a static page with no dependencies. It fetches `recipes.json`.
- **Build:** `scripts/build.py` validates every recipe against the schema below, then writes `_site/` (the page, its font, and `recipes.json`, all recipes in one file).
- **Deploy:** `.github/workflows/pages.yml` runs the build on every push and pull request, and deploys `_site/` to GitHub Pages from `main`.

Preview locally:

```sh
python3 scripts/build.py && python3 -m http.server -d _site
```

## Recipe schema

```js
{
  title: string,
  category: "Main" | "Side" | "Sauce",
  prepTime, cookTime, servings,     // strings or null
  proteinTotal: number | null,      // grams in the whole recipe at 1×
  dietTags: string[],               // subset of ["GF", "Vegan", "Vegetarian", "DF"]
  ingredientGroups: [
    { label: string | null, items: [ { name: string, amount: string } ] }
  ],
  steps: string[],
  notes: string | null,             // tips, swaps, protein per serving
  freezes: "yes" | "partial" | "no",
  freezeNote: string | null,        // what freezes and what to hold back
  sourceUrl, sourceDomain           // both strings or both null
}
```

- `amount` is a single string ("1½ cups", "pinch"). Sources are too inconsistent to store as numbers, so scaling multiplies every number it finds in the string instead. Put the unit right after its number ("2 cloves") so it can switch between singular and plural, and prefer fractions to decimals ("⅓ cup", not "0.3 cups"); a decimal is scaled as written, so a rounded one stays rounded. Write ranges with an en dash ("2–3") and units as tsp, tbsp, oz, and lb.
- Ingredient names start in lowercase, unless the first word is a proper noun or an abbreviation ("Greek yogurt", "GF tortillas").
- `proteinTotal` covers everything in the ingredient list at 1×, and the page multiplies it by the scale. Use `null` when there's no estimate, or when the list mixes a batch with a single serving, as the muesli does. Protein per serving goes in `notes`, and the page shows the first gram figure it finds there.
- `ingredientGroups` is always an array. An ungrouped list is one group with `label: null`.
- The slug is the filename, not a field.

Recipes credit their source. Steps are written in our own words, and the original is linked from each recipe.
