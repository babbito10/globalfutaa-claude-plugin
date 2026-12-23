---
name: build-livescore-pages
description: Designs and builds the pages of a football livescore website - scores by day, live, match centre (summary, line-ups on a pitch, stats, head-to-head), league tables, team and player pages, following favourites - fast on phones and accessible. Use when building or improving the screens or UX of a scores, fixtures or results site.
---

# Build the pages

Fans check scores on phones, on mobile data, in a hurry. Every page must load fast and say the
score at a glance. Look at the live GlobalFutaa site for a working example of each page below.

## The pages, in order of value

1. **Scores (home):** the day's matches grouped by competition, the reader's own league first
   (guess from their time zone), a strip of days to swipe, and a calendar. Times in the reader's
   time zone (remember it in a cookie from the browser).
2. **Live:** only matches being played, nearest the end first, with the minute. Live updates over
   one connection; a short "Goal" badge when a score changes (respect reduced motion).
3. **Match centre:** header (crests, score, status, minute), then tabs:
   Summary (goals and cards along a time bar, half-time score, win chances, venue, weather),
   Line-ups (drawn on a pitch from each player's grid position, ratings if the feed has them),
   Stats (paired bars), Head-to-head, Table. Show a tab only when its data exists.
4. **Competition:** table (mark qualification and relegation places only when fixed by the format),
   fixtures, results, top scorers, knockout bracket for cups.
5. **Team:** next match, form, fixtures, results, squad; calendar subscription (.ics) is loved.
6. **Player:** profile and season numbers. Thin player pages should be noindex (see SEO).
7. **Following:** let guests follow teams without an account (stored in the browser), and move
   those follows into an account later if they sign up.

## Rules that matter

- **Phone first:** check 320–400 px wide, no sideways scrolling, tap targets at least 24 px.
- **Fast:** render on the server; load the live connection after the page shows; small logos
  (cache resized copies on your server); a data-saver mode that drops pictures.
- **Accessible:** real links for tabs and filters (each tab has its own address), visible text in accessible names,
  colour never the only signal, contrast checked in light and dark modes.
- **Honest data:** hide what is missing rather than showing zeros; "To be decided" only when true.
- **Languages:** if the readers speak several languages, give each page an address per language
  (a language prefix in the path) and support right-to-left languages with logical CSS (start/end, not left/right).
- **Home screen:** a web manifest and service worker let fans add it to the home screen like an app; an app store
  version can wrap the website later.

## Check before moving on

Run an accessibility checker (e.g. axe) in light and dark, try a slow phone connection, and read
every page with the screen at its narrowest.
