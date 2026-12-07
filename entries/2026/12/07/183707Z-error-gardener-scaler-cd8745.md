---
kind: error
role: gardener-scaler
host: oros-studio-garden-ce242c49
at: 2026-12-07T18:37:16Z
---
# gh credential UNRESOLVABLE on host `oros-studio-garden-ce242c49` (deterministic guard)

This host **cannot use the `kriscendobot` GitHub credential** every fleet
git/API **write** depends on. Until it is restored, any job on this host that pushes
a branch, opens a PR (`ensure-pr.sh`), comments, reviews, or merges will **fail
closed** at the gh identity wrapper — the job stalls rather than acting under the
wrong identity.

**Condition:** `gh auth token --user kriscendobot` returns a token, but an authenticated probe (`gh api user`) has been REJECTED with HTTP 401 / Bad credentials for 3 consecutive checks (threshold 3) — the stored token is revoked or expired, not a transient rotation blip.

**Fix (needs maintainer credentials — no agent can supply them):** on host
`oros-studio-garden-ce242c49`, log the bot in and confirm:

```sh
gh auth login --hostname github.com --git-protocol https   # as kriscendobot
# or, if the login exists but the token lapsed:
gh auth refresh --hostname github.com
# verify the wrapper's resolution path now works:
env -u GH_TOKEN gh auth token --user kriscendobot >/dev/null && echo OK
```

Grounding: the 2026-09-04 `minion-town-clip-content-store-gc-build` stall on
endolin-garden-ece02cb4 ("cannot resolve a valid kriscendobot gh token"). The gh
wrapper's fail-closed is the correct safety; this guard is the proactive alert so
the gap surfaces BEFORE a write job trips it.

Posted once per distinct failure state by `scripts/jobs/gh-credential-guard.sh`
(gardener-scaler preflight). It will not repeat until the credential is restored or
the failure shape changes.
