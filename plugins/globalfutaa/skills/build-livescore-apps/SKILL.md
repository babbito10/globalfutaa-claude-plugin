---
name: build-livescore-apps
description: Takes a football livescore site to the platforms the user chooses - home-screen web app, Android (Google Play), iPhone and iPad (App Store), or all of them - by wrapping the website or building one native app that shares the same server and data. Covers store accounts, notifications, review and updates. Use when someone wants an Android or iOS app, an app store listing, push notifications on phones, or asks which platform to build for.
---

# Apps: web, Android and iPhone

Build once, reach every platform. The server, database and API stay the same whatever the user
chooses; only the front end changes. GlobalFutaa is a home-screen web
app first, with a Google Play version that is the same website in an app wrapper.

## Ask which platforms, then pick the path

| Path                                                    | Platforms                                               | Effort     | Good when                                                                  |
| ------------------------------------------------------- | ------------------------------------------------------- | ---------- | -------------------------------------------------------------------------- |
| 1. Home-screen web app (PWA)                            | Every phone and computer                                | Low        | Always do this first: free, no store, instant updates                      |
| 2. Website in an app wrapper                            | Android (Trusted Web Activity); iPhone (a web-view app) | Low–medium | They want a store listing quickly, one code base                           |
| 3. Native app (one code base, e.g. React Native / Expo) | Android and iPhone together                             | Higher     | They want app-only features, offline lists, in-app ads, a phone-first feel |

Recommend 1 → 2 for Android → 3 when the app has an audience. Never build two separate native apps.

## 1. Home-screen web app (all platforms)

- A web manifest (name, icons, colours, start page) and a small service worker with an offline page.
- A home-screen button where the browser offers it, and a short note for iPhone users, whose browser has no such button.
- Web push for match alerts works on Android and on iPhones from iOS 16.4 when the app is on the home screen.

## 2. Android: the website in Google Play

- Generate a Trusted Web Activity project (e.g. with Bubblewrap) from the web manifest.
- Prove the site and app belong together: publish a Digital Asset Links statement on the
  site with the app's signing certificate fingerprint.
- Keep the upload signing key **off the repository** (on the user's server or computer, backed up);
  build and sign the app bundle (.aab) in CI.
- Google Play: a developer account (one-off fee). New personal accounts must run a **closed test
  with at least 12 testers for 14 days** before going public: plan it early.
- Updates to the website appear in the app at once; a new app version is needed only for the wrapper.

## 2b. iPhone and iPad

- Apple rejects apps that are only a website in a frame (guideline 4.2). Add real app value: push
  alerts for followed teams, home-screen widgets, offline lists, native share.
- An Apple Developer account (yearly fee) and a Mac (or a cloud build service) to build and submit.
- If those are not worth it yet, the home-screen web app already works well on iPhones.

## 3. One native app for both

- React Native with Expo (or Flutter) builds Android and iPhone from one code base and can reuse the
  site's shared types and API client.
- Read data only from your own API, never from the football provider (keys stay on the server).
- Live scores over the same live connection as the website; notifications through each platform's
  push service (Expo's push service or Firebase/APNs directly).
- Store listings: screenshots per phone size, a privacy policy address, a data-safety / privacy
  nutrition form that matches what the app really collects, age rating.
- Betting content or odds change store rules and age ratings: leave them out unless decided.

## Before submitting to any store

Test on a small, cheap Android phone and an older iPhone screen size, on a slow connection; check
dark mode, large text and that every button is easy to tap.
