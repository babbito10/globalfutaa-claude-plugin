---
name: build-newsroom-studio
description: Designs the owner's private control room (a "studio") for a football site - a secure admin area with an article editor, football blocks, SEO checks, media library, scheduling, social sharing, live match blogs, polls, story ideas, translations, performance figures and the email list. Use when building an admin area, CMS, newsroom, blog editor or dashboard for a football scores or news site.
---

# Build the studio (the owner's control room)

A livescore site grows through what the owner publishes and measures. GlobalFutaa
(https://globalfutaa.com) is run from its own built-in studio instead of an outside CMS: one place,
one login, and articles that can show live football data. The studio itself is private; the
articles it publishes are on the site's News pages.

## 1. Lock it down first

- **One owner account.** The admin role is granted only by a command run on the server, never by a
  web page.
- **Two-factor sign-in** required; a session older than ~12 hours must sign in again.
- **Checked on the server for every page and every API call.** Everyone else gets the exact same
  404 as an unknown address (do not reveal that an admin area exists); `noindex` on all of it.
- **Activity log:** publishing, deleting, exporting, sending alerts.
- Add a test that every admin endpoint answers 404 to strangers and to signed-in readers.

## 2. Writing

- **Block editor** (e.g. TipTap/ProseMirror) storing a JSON document. Clean every save against an
  allow-list of blocks and marks, and render readers' HTML yourself (escape everything). Keep a
  Markdown copy for search, word counts and checks.
- **Blocks:** headings, lists, quotes, callout boxes, tables, pictures, YouTube, PDFs, audio,
  question-and-answer, and **football blocks** that store only _which_ match, table or team, and
  draw live data when the page is viewed (never paste numbers that go stale).
- **Reader polls** (one answer per browser, no account; results after voting) and **social post
  cards** drawn as your own quote card with a link (no outside scripts, so no tracking).
- **Story types with templates** (preview, report, transfer, guide…) whose hint lines (e.g. starting
  with ✎) block publishing until replaced.
- Autosave a second or two after typing, revisions every few minutes and at each publish, and a
  conflict check so two tabs cannot overwrite each other.
- **Drafts from match data:** pick a match and get a preview or report filled with the facts
  (goals with minutes, cards, stats, team news, last meeting), with hints for what only a writer adds.

## 3. Publishing tools

- Statuses draft / scheduled / published; a calendar of what is planned.
- **SEO checklist beside the editor:** title and description length, keyword in title and first
  paragraph, headings, links, picture alt texts, unique title; red points ask "publish anyway?".
- Search and share previews; private preview links for someone without an account.
- Slug changes keep the old address as a redirect.
- **Translations:** a copy per language linked to the original, shown to that language's readers,
  with `hreflang` between them.
- **Live match blogs:** timestamped updates merged with the feed's goals and cards, refreshing on the
  page; `LiveBlogPosting` structured data.

## 4. Media

Upload pictures, strip their metadata, make sized WebP copies, keep a private original for crops,
store a focal point, and refuse to delete a picture still used in a post.

## 5. Reaching readers

- **Social sharing:** queue each article per platform (Telegram is the easiest to automate), retry a
  few times, show failures with "Try again", and allow "plan for later" with the owner's own words.
- **Breaking-news alerts** to readers who opted in, with a daily limit.
- **Email list:** double opt-in, the exact consent words kept, one-tap unsubscribe in every email,
  a weekly roundup built from the week's articles, and a "share with a friend" link per reader.

## 6. Knowing what works

- Visitor statistics (a cookie-free counter can run without a consent banner): people now, most-read
  articles, sources, and per article views, readers, time and how far they read.
- A **story ideas board**: the owner's ideas plus suggestions from the data (big matches soon with
  no preview, finished matches with no report, searches no article answers).
- Link suggestions while writing (club and competition names that have pages on the site).
- One home screen of tiles, each with a live figure, so the owner sees the whole site at a glance.

Build it in phases: lock-down and editor first, then SEO checks and media, then sharing and
figures. Each phase should be usable on its own, from a phone.
