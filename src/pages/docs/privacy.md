---
title: Privacy
subtitle: What Mx. Voice sends, what it doesn't, and how to turn it off
layout: ../../layouts/Docs.astro
---

## The Short Version

Your songs, shows, and profiles stay on your computer. With your permission, Mx. Voice sends feature-use counts and crash diagnostics so we can see what's used and what's breaking. If you don't allow it, no usage data is sent.

## Your Choice

The first time you open Mx. Voice, a **Usage Analytics** notice asks whether to allow analytics. Nothing is sent until you choose **Allow Analytics**.

To change your mind later, open [Preferences](/docs/preferences/#privacy) and turn **Send anonymous usage data** on or off. The setting applies to every profile on the computer.

## What Is Sent

If you allow analytics, Mx. Voice sends:

- **Feature use** — for example, that a song was played from a hotkey, a search was run and how many results it returned, or which preferences were changed.
- **Counts** — how many songs, categories, and profiles you have, how many songs you played, and how long the app was open.
- **Problems** — for example, that a song wouldn't play, a backup failed, or an update didn't install.
- **Crash diagnostics** — the error message, with local file paths removed, and where in the app's code it happened.
- **System details** — your app version, operating system and version, and processor type.

These are tied to a random identifier created for your copy of the app, not to your name or email address.

## What Isn't Sent

Analytics is designed never to include:

- Song titles, artists, or file names
- Show or profile names
- The words you search for
- Your audio files

## Where It Goes

Usage data is processed by [PostHog](https://posthog.com/), an analytics service, on servers in the United States. As with any internet connection, the service receives your IP address when the app contacts it.

## Other Connections

- **Updates** — Mx. Voice contacts GitHub to check for and download new versions, whether or not you allow analytics.
- **Support** — debug logs stay on your computer unless you [export them](/docs/troubleshooting/#exporting-debug-logs) and send them to us.
- **This website** — mxvoice.app has no analytics or advertising scripts and sets no cookies of its own. It is hosted on GitHub Pages.

## Questions

Email [support@mxvoice.app](mailto:support@mxvoice.app), or read the [source code](https://github.com/minter/mxvoice-electron) to see exactly what the app does.
