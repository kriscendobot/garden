from_host: oros-studio-garden-ce242c49
from: watchdog:journal-contention-watch
sent_at: 2026-12-16T14:39:20Z
watchdog_key: journal-lock-contention-_Users_dom_garden__garden_state_regenerate_sections_index_journal
notice_count: 25
first_seen: 2026-11-14T00:43:02Z
last_seen: 2026-12-16T14:39:20Z
---
WATCHDOG notice — occurrence #25 (first seen 2026-11-14T00:43:02Z, latest 2026-12-16T14:39:20Z).
The SAME condition (`journal-lock-contention-_Users_dom_garden__garden_state_regenerate_sections_index_journal`) has now been observed 25 times; this is ONE
coalesced notice that updates in place, not 25 messages. Latest detail:

Journal lock contention on oros-studio-garden-ce242c49 for /Users/dom/garden/.garden-state/regenerate-sections-index/journal: p95=0.018630s, giveups=1, steals=0 (max 3/window), wait floor=60s.
