from_host: oros-studio-garden-ce242c49
from: watchdog:journal-contention-watch
sent_at: 2026-12-03T02:39:48Z
watchdog_key: journal-lock-contention-_Users_dom_garden__garden_state_regenerate_sections_index_journal
notice_count: 15
first_seen: 2026-11-14T00:43:02Z
last_seen: 2026-12-03T02:39:48Z
---
WATCHDOG notice — occurrence #15 (first seen 2026-11-14T00:43:02Z, latest 2026-12-03T02:39:48Z).
The SAME condition (`journal-lock-contention-_Users_dom_garden__garden_state_regenerate_sections_index_journal`) has now been observed 15 times; this is ONE
coalesced notice that updates in place, not 15 messages. Latest detail:

Journal lock contention on oros-studio-garden-ce242c49 for /Users/dom/garden/.garden-state/regenerate-sections-index/journal: p95=0.021557s, giveups=1, steals=0 (max 3/window), wait floor=60s.
