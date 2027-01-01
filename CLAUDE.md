# Project notes

Plate 78 is a static, installable PWA hosted from the repository root on GitHub Pages.

## Files

- `index.html`: UI, day-by-day meal data, weekly gym schedule, and prescribed exercise progression.
- `exercises.json`: exercise ids and matching MoveKit or YouTube demo URLs.
- `service-worker.js`: offline asset cache; bump its cache name after changing app assets.
- `manifest.json`, icons, logo, and local fonts: install metadata and branding.

## Editing

- Edit `RECIPES` and `DAY_PLAN` for meals and the daily task sheet. Keep servings, ingredients, and cooking steps aligned with the daily plan.
- Edit `WORKOUT` and the week-by-week prescription tables for training. Monday is Upper A, Tuesday is intervals and abs, Wednesday is Lower A, Thursday is stamina walk, Friday is Upper B, Saturday is Lower B, and Sunday is rest.
- For clickable exercise demonstrations, use the matching `moveKitUrl` or `youtubeUrl` in `exercises.json`; links open in a new tab.
- Workout rows display the selected week’s exact sets, reps, load, time, speed, and incline from the 8-week gym charts starting 4 Jan.
- Fruit, chaas, kanji from week 2, water checkpoints, creatine as its own row after breakfast, and evening supplements are shown with the selected day's tasks. There is no grocery checklist section.
- Chicken: no marinade. Chicken rice is pan-cooked with turmeric, salt, and pepper. Chicken sandwich is cooked fully, then sliced. Chicken soup is simmered in water with ginger and pepper.
- Thursday is two parts: this week’s flat walk or easy cycle at a talkable pace, then 10 min hip, chest, and upper-back mobility. The 10 min is stretching, not extra walking.
- GitHub Pages uses relative paths. Configure Settings → Pages to deploy `main` from `/ (root)`.
