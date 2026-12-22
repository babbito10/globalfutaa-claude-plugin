# GlobalFutaa playbooks for Claude

Build your own football livescore website and apps with Claude, step by step, using the method behind
**GlobalFutaa**, a live football scores and news site: https://globalfutaa.com

Made by Toolfiti.

## What you get

A Claude plugin with eight playbooks and two commands. **Cross-platform:** build for the web,
Android, iPhone or all three, whichever you choose; the server and data are shared. You talk to Claude in plain words; it asks
a few questions, makes a plan for your site and builds it with you, warning you about the mistakes
we made along the way.

| Playbook                | What it does                                                                           |
| ----------------------- | -------------------------------------------------------------------------------------- |
| `plan-livescore-site`   | Asks about your leagues, readers, budget and hosting; gives an ordered plan            |
| `choose-football-data`  | Compares football data providers: current season, coverage, limits, price              |
| `fetch-and-pace-data`   | The worker, database and live updates; pacing the daily request allowance              |
| `build-livescore-pages` | Scores, live, match centre, tables, team and player pages, phone first                 |
| `livescore-seo-growth`  | Search engines, sitemaps, structured data, Google News, widget, communities            |
| `launch-livescore-site` | Private preview, hosting, security, privacy, backups and a go-live checklist           |
| `build-livescore-apps`  | Installable web app, Android (Google Play) and iPhone (App Store), or one app for both |
| `build-newsroom-studio` | The owner's private studio: editor, football blocks, SEO checks, sharing, figures      |

| Command                     | What it does                                      |
| --------------------------- | ------------------------------------------------- |
| `/globalfutaa:start`        | Starts the guided build                           |
| `/globalfutaa:launch-check` | Checks your site is ready to go public (✅ ⚠️ ❌) |

You do not need to name a playbook: ask Claude naturally ("help me choose a football API",
"get my scores site on Google News") and it uses the right one.

## Install

In Claude Code:

```
/plugin marketplace add babbito10/globalfutaa-claude-plugin
/plugin install globalfutaa@globalfutaa
```

Then type `/globalfutaa:start`.

## Good to know

- The playbooks are the method only: no code, keys or accounts are included. Claude writes your
  site's code with you, and you sign up with your own football data provider.
- Never paste API keys into the chat; Claude tells you where to put them on your server.
- See every page the playbooks describe working on https://globalfutaa.com.
- Updates: new versions are published here; run `/plugin marketplace update globalfutaa` (or turn
  on auto-update) to get them.

## What's new

- **1.0.3** (22 Dec 2026): playbook wording tidied for the Claude directory (no web addresses, install or command words inside the plugin).
- **1.0.2** (22 Dec 2026): the plugin folder's README no longer holds install commands or web addresses (directory policy).
- **1.0.1** (22 Dec 2026): links to the guide, support, privacy policy and terms.
- **1.0.0** (22 Dec 2026): first release, eight playbooks and two commands.

## Licence

CC BY 4.0: use and adapt freely with credit to Toolfiti (GlobalFutaa). See `LICENSE`.
