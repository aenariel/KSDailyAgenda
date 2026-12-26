# KSDailyAgenda

Daily agenda generator for Kingshot alliances: picks the day's events from the 28-day cycle and builds three ready-to-paste messages
(the alliance "Group info" message, a compact "Normal message" for group chats and a "Kingdom message" without the alliance's own times).

Live page: https://aenariel.github.io/KSDailyAgenda/

## Files

- `index.html` – the whole app (no build step, no server). Your alliances, times and daily notes are stored in your own browser (localStorage).
  Use *Backup and reset → Show everything / Import* to move your data to another browser or device.
- `events.json` – the fixed events shared by every kingdom (Brawl, Strongest Governor, KvK, Castle Battle…).
  When editing it, **increase `version`**: open pages then replace their fixed events with the new list, keeping each user's on/off ticks.
- `edit.html` – form editor for `events.json`. It raises the version by one and publishes through the GitHub API with a fine-grained token
  (only this repository, *Contents: Read and write*; kept in your browser if you tick "Remember"), or downloads the file to upload by hand.
  It refuses to publish if a newer version went out after the page loaded the file.

## Notes

- Dates use the game's UTC day. The cycle start (`anchor`) is the Monday of an Alliance Brawl week.
- Kingdom-specific events (Fishing Tournament, Mystic Divination, Desert Trial / Champion's Way…) are edited in the page (card *Kingdoms*) and stay local.
- *Alliances* and *Kingdoms* are lists: each alliance has a 3-character tag, its times and a kingdom; each kingdom has its event dates. The selector at the top only chooses which alliance the message is for.
- Kingdoms are named by number with `#` (`#1130`); older names like `K1130` are renamed when the page opens.
- Sanctuary & Fortress battles are on Fridays at the slot most voted at sign-up: 3, 9, 13, 14 or 17 UTC. Until a battle is picked, Friday shows "time TBD". The picker only shows on Fridays; the message groups them, e.g. `Sanctuaries: #6 (13 UTC), #7 & #12 (14 UTC)`.

## events.json

Read by this page (GitHub version) and by KSCompanion; a higher `version` replaces the old content (each person's on/off ticks of the fixed events are kept).

- `shared.anchor`, `shared.cycle`, `shared.special`: the fixed events. Cycle options: `days` (days of the event to show, empty = all), `lastDay` (mark the last day), `highlight` (stands out and gets a 🌟 automatically; don't type the star in the icon).
- `shared.kingdomEvents`: formats of the kingdom rotating events (Fishing, Desert Trial / Champion's Way, …), edited in `edit.html`. On a new `version`, existing events (same id or name) take the new length, cycle and options and keep their dates, on/off, name and icon; a new event is added to every kingdom without a date and shows nothing until its start date is set under Kingdoms.
- `shared.trials`: Mystic Trials with ratio and weekdays (0 = Monday). Replaces the page's list.
- `shared.slots`: possible hours (UTC) of `eternity` (Eternity's Reach) and `battles` (Friday Sanctuary/Fortress).
- `shared.legions`: per legion event, registration days (`regFrom`–`regTo`) and `battleDay`, counted in days of the event `ev`. Applied to the legion times and to the registration reminders.

