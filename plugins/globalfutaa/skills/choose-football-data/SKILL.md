---
name: choose-football-data
description: Helps choose and compare football (soccer) data providers for a livescore site - coverage, current-season access, match details, request limits, price and terms - and plans a free start with a paid launch. Use when someone asks which football API or data feed to use, compares providers, or hits a free-plan limit.
---

# Choose the football data

The data provider decides what the site can show. Choose with evidence, not by the homepage.
(Method from GlobalFutaa, https://globalfutaa.com, which has run on more than one feed.)

## What to check for each provider

Ask the user to sign up for the free plan and test with their own key, or read the provider's
current pricing and documentation pages. **Prices and plans change: always check them today and
say the date you checked.** Compare on:

| Question                        | Why it matters                                                                  |
| ------------------------------- | ------------------------------------------------------------------------------- |
| Current season on this plan?    | Some free plans only serve past seasons: useless for live scores.               |
| Which competitions?             | Their readers' leagues (e.g. African or Asian leagues) may be paid only.        |
| Live speed                      | How soon a goal appears (seconds vs minutes).                                   |
| Match details                   | Events, line-ups (with positions), statistics, player ratings.                  |
| Tables, top scorers, squads     | Some providers lack them; the site can count top scorers from goals instead.    |
| Requests per minute and per day | Sets how often live scores can refresh.                                         |
| Photos and badges               | May you show them? From whose servers?                                          |
| Terms                           | Credit line required? Caching allowed? Use from shared cloud addresses allowed? |

## A path that works

1. **Building:** a free plan for fixtures, results and tables of the main leagues, plus sample data
   for match details.
2. **Launch:** a paid plan (often about $10–20 a month for several thousand requests a day) that
   covers the current season with events, line-ups and statistics.
3. **Later:** a second feed only for what the first lacks (e.g. highlight videos), never two feeds
   for the same thing without a way to match their clubs and matches.

## Rules

- **Clients never call the provider.** The server fetches, stores and serves; the key stays on the
  server. Browsers and apps read only your own API.
- Put each provider behind its own small connector that returns your own data shapes, so a
  provider can be swapped without touching the pages.
- Record a few real answers (with any personal fields removed) as test fixtures.
- Some providers suspend free accounts used from shared cloud or sandbox addresses: test from the
  user's own server or computer.
- Betting odds may be offered: showing them can bring legal duties in many countries; leave them
  out unless the owner decides otherwise.
