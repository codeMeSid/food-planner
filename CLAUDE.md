# Project notes

Plate 78 is a static, installable PWA hosted from the repository root on GitHub Pages.

## Files

- `index.html`: UI, day-by-day meal data, weekly gym schedule, and local workout logging.
- `exercises.json`: exercise ids and matching direct MoveKit page URLs.
- `service-worker.js`: offline asset cache; bump its cache name after changing app assets.
- `manifest.json`, icons, logo, and local fonts: install metadata and branding.

## Editing

- Edit `RECIPES` and `PLAN` for meals. Keep servings quick and practical with the user's preferred foods and available vegetables.
- Edit `WORKOUT`/`GYM_LIFT_A`/`GYM_LIFT_B` for training. Keep three full-body strength days and easy gym recovery days. Include direct arm work and measured progression.
- For clickable exercise demonstrations, use the matching `moveKitUrl` in `exercises.json`; links open the MoveKit page in a new tab.
- Workout records use browser localStorage (`plate78_workout_log`). No server-side account or sync.
- Fruit guidance is shown with the selected day's meals. There is no grocery checklist section.
- GitHub Pages uses relative paths. Configure Settings → Pages to deploy `main` from `/ (root)`.
