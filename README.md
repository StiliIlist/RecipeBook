# RecipeBook — Application Development Exercise

**Supporting learning project**

Contains a browser application titled RecipeMaster Pro. This is a supplementary application-development exercise rather than a flagship operations management case study.

[View application source](index.html). Download a copy to inspect it in a browser. Features and interactive behavior have not been independently validated.

## Management case brief
**Situation / task:** Scale recipes consistently for different serving counts.

**Analysis / solution:** Serving ratio, ingredient quantities, recipe management and meal planning.

**Recommendation / illustrative result:** Validate serving counts as integers 1–100; preserve original recipe quantities when scaling.

**Validation and lessons:** Browser smoke passed previously; unit conversions and timers need expanded QA.

[Continuous improvement history](IMPROVEMENT_LOG.md)

## Featured operations management portfolio
[Explore the curated portfolio](https://github.com/StiliIlist/vendor-scaled-operations-lab-Select-Public./blob/main/PORTFOLIO.md).


## Application file and review guide

[index.html](index.html) is the single application artifact. Source functions cover recipe creation/editing, ingredient management, search, cooking-mode steps and timers, serving scaling and meal planning. These are observed implementation areas, not independently tested functionality.

**Operations learning connection:** standard recipes and portion scaling illustrate standardized work. Reference example: a recipe for 4 servings requiring 200 g scales to 300 g for 6 servings (factor 1.5), assuming linear ingredient scaling. Real cooking times and process constraints need not scale linearly.

Proposed tests: create/edit/delete a fictional recipe, check ingredient quantities at multiple serving counts, timer behavior, navigation and meal plan changes, and verify persistence where implemented. No food safety or nutrition validation is claimed.

## Continuous improvement update
New recipe saves reject serving counts outside integer 1–100 and negative/nonfinite ingredient quantities; scaling guards against invalid legacy base servings. Browser acceptance remains pending.

## Continuous improvement history
[Improvement log](IMPROVEMENT_LOG.md) — dated changes, scoped QA evidence, unresolved defects and next actions.
