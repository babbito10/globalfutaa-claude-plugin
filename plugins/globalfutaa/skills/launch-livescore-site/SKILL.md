---
name: launch-livescore-site
description: Takes a football livescore site from private preview to public launch safely - password-protected preview, hosting, HTTPS, backups, monitoring, security headers, privacy and cookie consent, legal pages, then a go-live checklist. Use when someone deploys, hosts, secures or launches a scores site, or asks for a launch check.
---

# Launch safely

GlobalFutaa ran as a private, password-protected preview for weeks
before launch, then went public by flipping one setting. Do the same.

## While building: a private preview

- Put the whole site behind a password at the web server, and send noindex everywhere, so
  search engines never see half-built pages. Exempt only what must stay reachable (the health
  check for the uptime monitor, the app manifest and icons).
- Going public = one setting that removes the password and the noindex, then a redeploy.

## Hosting (simple and cheap)

- One small virtual server is enough to start (1–2 CPUs, 4 GB memory), upgraded when needed.
- Containers for the web, API, worker, database and cache, each with a memory limit; swap on.
- A reverse proxy with automatic HTTPS (e.g. Caddy). Build images in CI, not on the server.
- Keep secrets in the hosting provider's secure secret manager, separate from the project files.
- Nightly database dump kept off the server too, and a monthly test that a restore works.

## Security

- Security headers: a content security policy that stops other sites framing your pages and blocks
  plugins, a frame-options header and a permissions policy. Only the widget may be framed by other sites.
- Rate-limit sign-in, forms and votes; refuse changes from other origins.
- Check redirect targets taken from visitors (such as a "return to" page after sign-in) are your own pages.
- Fetch pictures only from the data providers' hosts (no open image proxy).
- Admin area: one owner account, two-factor sign-in, checked on the server for every request,
  and a plain 404 for everyone else.

## Privacy and legal

- Privacy policy that matches what is really stored; terms; a contact address.
- Cookie consent before any analytics or ads cookies (a privacy-friendly, cookie-free counter can
  run without it).
- Data credit lines if the provider's terms require them.
- A copy of their data on request and account deletion, if there are accounts.

## Go-live checklist

Run through it with the user and mark each ✅ / ⚠️ / ❌:

1. Home page and a match page load over HTTPS on a phone; the www address redirects to the main one.
2. Password and noindex removed; the robots rules allow crawling; sitemap lists real pages.
3. Live scores update during a match; health check green; uptime monitor alerting.
4. Backups ran last night; restore test passed.
5. Security headers present; admin returns 404 when signed out.
6. Privacy, terms and cookie consent in place; analytics only after consent.
7. Search Console and Bing verified, sitemaps submitted.
8. Social profiles and share images ready; first article published.
