# KSDailyAgenda log

Batch history (newest first). Current state and rules live in the project status doc.

## 2026-12-26 — kingdom message
- Third message, "Kingdom message": same format and limits as the normal message, for the whole kingdom.
- No Bear Traps or alliance hours: times tied to an event show only the event's name; typed "extra lines" with a UTC hour are left out.
- Swordland and Tri-Alliance show on their battle day (`shared.legions`) even if the alliance has no times set; Fridays show "Sanctuary & Fortress battles".
- Normal and kingdom messages no longer start with an empty line (option removed); the line break saved puts an empty line after the week's main event.
- Legions without an hour (all rows of the event empty) are one line with the event's name under "Today", as already under "Tomorrow".
- Checked over 56 days: the Group info message is unchanged; both short messages stay within 10 line breaks.

## 2026-12-23 — deadlines in events.json v12
- `shared.deadlines` (event, text, day, UTC hour; 24 UTC = end of the day), editable in edit.html. Used by KSCompanion only.
- Seen in game (#2116): votes close at the end of day 2, Championship registration on day 2 at 23 UTC, Tri-Alliance legions at the end of day 4. Swordland legions: same hour assumed.

## 2026-12-22 — short names, "Mobilization week (day #2)", events.json v10
- `short` per event (SCHEMA 21), editable in the agenda and edit.html; empty = full name. Used in the main event's line and in the whole group message.
- The main event's line is now "[icon] [short name] week (day #N)" instead of "Main event: …".

## 2026-12-22 — main event, free periods, events.json v9
- `main` per event (SCHEMA 20): "Main event: …" right after the title and first in the group message; removed from the other lists.
- "Every" takes any number of days (agenda and edit.html), counted from the date in "Starts"; dates also show the next run.
- Changing a published kingdom event's period keeps the current or next run (it used to jump: start mod the new period).
- Finder's Fortune: base run 06/12 (likely, not confirmed), every 28 → next 03/01. The old editor had kept a wrong predicted run (20/12).
- Core checks in Node, layout check of both pages, saved-state upgrade from schema 19.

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
