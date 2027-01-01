# Plate 78

A phone-friendly daily plan: morning routine, meals with cooking steps, water checkpoints, evening supplements, and the 8-week gym charts from 4 Jan through 22 Feb. Training days are Monday Upper A, Tuesday intervals and abs, Wednesday Lower A, Thursday stamina walk, Friday Upper B, Saturday Lower B, and Sunday rest.

## Run locally

From this folder, start any static HTTP server and open the served address. For example:

```sh
python3 -m http.server 8765
```

The app uses relative paths and works from a GitHub Pages project URL. MoveKit and YouTube demos need internet access.

## GitHub Pages

The repository root contains the site and `.nojekyll`. In **Settings → Pages**, select **Deploy from a branch**, `main`, and `/ (root)`. Once enabled, pushes to `main` publish the site at `https://codemesid.github.io/food-planner/`.

## Plan details

Edit `RECIPES`, `DAY_PLAN`, and `WORKOUT` in `index.html`. Update exercise links in `exercises.json`. Starter loads are listed on the gym charts. Go up only if every set finished with about 2 reps to spare; otherwise repeat last week.
