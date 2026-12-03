# KSDailyAgenda log

Batch history (newest first). Current state and rules live in the project status doc.

## 2026-12-03 — automatic star, kingdom event templates, Viking Vengeance defaults
- `highlight` adds 🌟 automatically (agenda and app); stars typed in icons are stripped by a migration (SCHEMA 19).
  Alliance Brawl highlight off; Castle Battle and KvK on.
- `shared.kingdomEvents` in events.json (v5), editable in edit.html ("Kingdom events" card). Existing events (by id
  or name) take the new format and keep dates, on/off, name and icon; missing ones are added without a date
  ("⚠ set the start date") and show nothing until set. Gen 4+ name/icon per template (Champion's Way).
- New alliances start with default times, all off, including Viking Vengeance day 1 and day 3 rows; a checkbox
  copies the active alliance's times instead.
- Browser tests (Playwright, 390 px, large text): 17/17.

## 2026-11 (earlier batches, summarised)
- KSPlanner-style cards; kingdom and alliance lists; Friday-only battle picker; grouped battle lines.
- edit.html publishes events.json through the GitHub contents API (fine-grained token, Contents: Read and write).
- Plain-character buttons; lines only between sections; card order Kingdoms, Alliances, Alliance and date, …, Settings.
- events.json fetched with `cache: 'no-cache'`; GitHub Pages can still serve the old file for ~10 min after a push.
