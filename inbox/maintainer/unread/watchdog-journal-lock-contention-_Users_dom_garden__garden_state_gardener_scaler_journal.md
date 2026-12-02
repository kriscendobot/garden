from_host: oros-studio-garden-ce242c49
from: watchdog:journal-contention-watch
sent_at: 2026-12-02T18:39:27Z
watchdog_key: journal-lock-contention-_Users_dom_garden__garden_state_gardener_scaler_journal
notice_count: 24
first_seen: 2026-11-13T01:21:58Z
last_seen: 2026-12-02T18:39:27Z
---
WATCHDOG notice — occurrence #24 (first seen 2026-11-13T01:21:58Z, latest 2026-12-02T18:39:27Z).
The SAME condition (`journal-lock-contention-_Users_dom_garden__garden_state_gardener_scaler_journal`) has now been observed 24 times; this is ONE
coalesced notice that updates in place, not 24 messages. Latest detail:

Journal lock contention on oros-studio-garden-ce242c49 for /Users/dom/garden/.garden-state/gardener-scaler/journal: p95=0.022184s, giveups=1, steals=0 (max 3/window), wait floor=60s.
