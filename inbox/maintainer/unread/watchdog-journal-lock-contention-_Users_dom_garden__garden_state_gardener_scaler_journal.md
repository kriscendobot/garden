from_host: oros-studio-garden-ce242c49
from: watchdog:journal-contention-watch
sent_at: 2026-12-27T08:40:06Z
watchdog_key: journal-lock-contention-_Users_dom_garden__garden_state_gardener_scaler_journal
notice_count: 57
first_seen: 2026-11-13T01:21:58Z
last_seen: 2026-12-27T08:40:06Z
---
WATCHDOG notice — occurrence #57 (first seen 2026-11-13T01:21:58Z, latest 2026-12-27T08:40:06Z).
The SAME condition (`journal-lock-contention-_Users_dom_garden__garden_state_gardener_scaler_journal`) has now been observed 57 times; this is ONE
coalesced notice that updates in place, not 57 messages. Latest detail:

Journal lock contention on oros-studio-garden-ce242c49 for /Users/dom/garden/.garden-state/gardener-scaler/journal: p95=0.024847s, giveups=1, steals=0 (max 3/window), wait floor=60s.
