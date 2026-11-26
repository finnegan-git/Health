# Health

Personal health data tooling.

## Sleep Ledger (`sleep-ledger.html`)

A single-page Claude Artifact that connects to the Fitbit Web API straight from
the browser (OAuth 2.0 authorization code flow with PKCE, "Personal" app type,
no server or client secret), pulls nightly sleep logs, caches them locally and
in the artifact's private database, and charts the last 7 / 30 / 90 / 365
nights.

Published at: https://claude.ai/artifact/5JybuWWuFDPnRjhVJFwmhj

Data model (one document per night in the `nights` collection, keyed by
Fitbit's `dateOfSleep`): bed/wake times, minutes asleep / in bed / awake,
efficiency, deep / light / REM / wake minutes (when Fitbit recorded stages),
naps, and the source log ids. `meta/status` holds the last sync time and the
date span covered. The page also exports the same records as CSV.
