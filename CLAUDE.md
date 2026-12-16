# Project notes

Plate 78 is a static, installable PWA hosted from the repository root on GitHub Pages.

## Files

- `index.html`: UI, day-by-day meal data, weekly gym schedule, and prescribed exercise progression.
- `exercises.json`: exercise ids and matching MoveKit or YouTube demo URLs.
- `service-worker.js`: offline asset cache; bump its cache name after changing app assets.
- `manifest.json`, icons, logo, and local fonts: install metadata and branding.

## Editing

- Edit `RECIPES` and `PLAN` for meals. Keep servings quick and practical with the user's preferred foods and available vegetables.
- Edit the `GYM_*` arrays and `WORKOUT` for training. Schedule five lifting days Tuesday through Saturday; Sunday and Monday are rest days. Treadmill is only each lifting day's warm-up and cool-down. Include direct arm and core work with measured progression.
- For clickable exercise demonstrations, use the matching `moveKitUrl` or `youtubeUrl` in `exercises.json`; links open in a new tab.
- Workout rows display the current week’s exact reps, load, treadmill speed, and incline. Progression starts from conservative novice estimates.
- Fruit guidance is shown with the selected day's meals. There is no grocery checklist section.
- GitHub Pages uses relative paths. Configure Settings → Pages to deploy `main` from `/ (root)`.
