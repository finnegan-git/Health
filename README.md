# Health

Personal health data tooling.

## Sleep Ledger (`sleep-ledger.html`)

A single-page Claude Artifact that reads Fitbit sleep sessions through the
Google Health API straight from the browser (Google OAuth 2.0 authorization
code flow with PKCE and offline access, personal Google Cloud project, no
server), caches nights locally and in the artifact's private database, and
charts the last 7 / 30 / 90 / 365 nights. The legacy Fitbit Web API was shut
off on 2026-11-02, so the page targets
`GET https://health.googleapis.com/v4/users/me/dataTypes/sleep/dataPoints`
with a `sleep.interval.civil_end_time` filter and the
`googlehealth.sleep.readonly` scope.

Setup: create a Google Cloud project via developers.google.com/health/setup
(Web server client, redirect URI = the artifact URL), add yourself as a test
user and add the sleep read-only scope, then paste the client ID and secret
into the page. Projects left in Testing issue refresh tokens that expire after
7 days; publishing the app removes that limit.

Published at: https://claude.ai/artifact/5JybuWWuFDPnRjhVJFwmhj

Data model (one document per night in the `nights` collection, keyed by
Fitbit's `dateOfSleep`): bed/wake times, minutes asleep / in bed / awake,
efficiency (computed as asleep / sleep period), deep / light / REM / wake minutes (when Fitbit recorded stages),
naps, and the source log ids. `meta/status` holds the last sync time and the
date span covered. The page also exports the same records as CSV.
