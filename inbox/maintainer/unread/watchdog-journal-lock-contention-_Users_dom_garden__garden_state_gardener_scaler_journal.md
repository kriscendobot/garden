from_host: oros-studio-garden-ce242c49
from: watchdog:journal-contention-watch
sent_at: 2026-11-30T06:40:58Z
watchdog_key: journal-lock-contention-_Users_dom_garden__garden_state_gardener_scaler_journal
notice_count: 19
first_seen: 2026-11-13T01:21:58Z
last_seen: 2026-11-30T06:40:58Z
---
WATCHDOG notice — occurrence #19 (first seen 2026-11-13T01:21:58Z, latest 2026-11-30T06:40:58Z).
The SAME condition (`journal-lock-contention-_Users_dom_garden__garden_state_gardener_scaler_journal`) has now been observed 19 times; this is ONE
coalesced notice that updates in place, not 19 messages. Latest detail:

Journal lock contention on oros-studio-garden-ce242c49 for /Users/dom/garden/.garden-state/gardener-scaler/journal: p95=0.024104s, giveups=1, steals=0 (max 3/window), wait floor=60s.
