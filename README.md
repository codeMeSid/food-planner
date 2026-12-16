# Plate 78

A phone-friendly food and training plan for one person: day-by-day quick Indian meals, five gym days (three strength days, two treadmill and stretch days) plus two rest days, prescribed weekly loads and reps, treadmill settings, and direct links to matching MoveKit exercise pages. Meal protein figures are estimates; check food and supplement labels.

## Run locally

From this folder, start any static HTTP server and open the served address. For example:

```sh
python3 -m http.server 8765
```

The app uses relative paths and works from a GitHub Pages project URL. Exercise logs are stored on the current device. MoveKit pages need internet access.

## GitHub Pages

The repository root contains the site and `.nojekyll`. In **Settings → Pages**, select **Deploy from a branch**, `main`, and `/ (root)`. Once enabled, pushes to `main` publish the site at `https://codemesid.github.io/food-planner/`.

## Plan details

Edit `RECIPES`, `PLAN`, and `WORKOUT` in `index.html`. Update exercise links in `exercises.json`. Starter loads are listed in the gym plan and increase every three-week block; repeat a week if the listed reps cannot be completed with controlled form.
