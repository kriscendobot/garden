from_host: oros-studio-garden-ce242c49
from: watchdog:journal-contention-watch
sent_at: 2026-12-12T08:48:31Z
watchdog_key: journal-lock-contention-_Users_dom_garden__garden_state_sysop_journal
notice_count: 32
first_seen: 2026-11-13T12:42:09Z
last_seen: 2026-12-12T08:48:31Z
---
WATCHDOG notice — occurrence #32 (first seen 2026-11-13T12:42:09Z, latest 2026-12-12T08:48:31Z).
The SAME condition (`journal-lock-contention-_Users_dom_garden__garden_state_sysop_journal`) has now been observed 32 times; this is ONE
coalesced notice that updates in place, not 32 messages. Latest detail:

Journal lock contention on oros-studio-garden-ce242c49 for /Users/dom/garden/.garden-state/sysop/journal: p95=0.026099s, giveups=1, steals=0 (max 3/window), wait floor=60s.
