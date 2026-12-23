---
name: fetch-and-pace-data
description: Designs the data side of a football livescore site - a background worker that fetches from the provider, stores matches in a database, pushes live updates, paces requests to the daily allowance and repairs stuck or duplicated matches. Use when building the server, database, sync jobs or live updates of a scores site, or when requests run out or scores get stuck.
---

# Fetch, store and pace the data

A livescore site is mostly a careful data pipeline. GlobalFutaa runs
this way on one small server.

## Shape

Data flows one way: the provider's API, then a worker running scheduled jobs, then your database,
then your own API, then the pages or app. The worker also publishes each change through a
publish/subscribe channel to a live connection in every open browser.

- **Worker:** the only part that talks to the provider. Fetches, normalises to your own shapes,
  stores, and publishes what changed.
- **Database:** competitions, seasons, teams, players, matches, events, line-ups, statistics,
  standings, plus a table mapping each provider's IDs to yours (the provider, the kind of
  record, the provider's ID and your ID), so a second provider can join later.
- **API:** serves pages from the database, with a short cache (seconds) on busy lists.
- **Live updates:** worker → pub/sub channel → one live connection per browser page, grouped in
  rooms (all live matches, one match, one competition). After a reconnect, refresh the page data to
  catch missed updates.

## Jobs (adapt the timing to the allowance)

| Job                | When                                                                 | Notes                                              |
| ------------------ | -------------------------------------------------------------------- | -------------------------------------------------- |
| Competitions       | daily                                                                |                                                    |
| Fixtures           | every few hours                                                      | also corrects kick-off changes                     |
| Live               | every minute, only while matches are on                              | stop when nothing is live                          |
| Match details      | live matches when score or status changes; finished ones until final | events, line-ups, stats                            |
| Standings, scorers | daily, and a few minutes after a match ends                          |                                                    |
| Team details       | a few teams at a time, each weekly                                   | squads, coach, stadium                             |
| Stuck matches      | every 10 min                                                         | still "live" hours after kick-off? look it up once |

Run jobs one at a time with a timeout on every request (e.g. 20 s), so one hung call cannot stall
the rest. Validate matches one by one: skip and log one the code cannot use, never fail the sync.

## Pace the daily allowance

Read the provider's "requests remaining" header after each call. Compare what is left with the
share of the day left (allowance renews at a fixed time, often midnight UTC):

- Plenty left → live every minute, routine refreshes, extras.
- Behind → live every 2–5 minutes; details only when something happened (a goal, a new status).
- Very low (under ~5 %) → only goals and status changes of live matches. Keep a small reserve:
  a final score that never arrives is worse than a slow one.
- Save only matches that changed, and ask per competition when that is cheaper than whole days.

## Repairs

- **Duplicates across feeds:** match a fixture by competition, kick-off within ±36 hours and at
  least one club the same; then merge the clubs (every ID, match, table and follower moves to one).
- **Matches stuck as live:** treat a match as live only up to ~4 hours after kick-off in the API;
  look up older ones one by one.
- **Late feeds:** do not send alerts for news that arrives hours late.

## Check

Add a public health endpoint that fails when live scores are older than ~20 minutes during
matches or fixtures older than ~8 hours, and point an uptime monitor at it.
