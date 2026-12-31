---
title: Holding Tank
subtitle: Stage songs for quick access or automatic playlist playback
layout: ../../layouts/Docs.astro
image: /docs/holding-tank.png
---

## Overview

The Holding Tank is on the left side of the Mx. Voice window. It's a staging area where you can collect songs for a show. It operates in two modes: **Storage** for individual access, or **Playlist** for automatic sequential playback.

The holding tank is part of the loaded [show](/docs/shows/). Changes are kept only when you save the show with **Shows → Save**.

<img src="/docs/holding-tank.png" alt="Holding Tank" width="300" />

## Storage vs. Playlist Mode

Use the two mode buttons in the holding tank header to switch between modes.

| Mode | Behavior |
| --- | --- |
| **Storage** (default) | Songs are played individually. Click a song to select it, double-click to play. Playback stops at the end of each song. |
| **Playlist** | Songs play automatically in sequence. When one song ends, the next starts. A speaker icon indicates the currently playing track. |

To blend each song into the next in Playlist mode, set **Crossfade (seconds)** in [Preferences](/docs/preferences/#audio-controls).

## Adding Songs

- **Drag and drop** — Drag a song from the search results into the holding tank list.
- **Shift+Tab** — Select a song in the search results and press **Shift+Tab** to add it to the holding tank.

Songs can be reordered by dragging them within the holding tank list.

## Tabs

Like hotkeys, the holding tank has **5 tabs** for organizing different groups of songs. Each tab maintains its own song list independently.

- **Switch tabs** by clicking the tab numbers (1–5).
- **Rename a tab** by double-clicking it, or by choosing **Rename** from the **⋯** menu at the end of the tab row.

The **⋯** menu (or right-clicking a tab) has every tab action: rename, clear, **Save Tab to File…**, and **Load Tab from File…**.

## Removing Songs

- **Remove one** — Select a song and press **Delete** to remove it from the list.
- **Clear a tab** — Choose **Clear** from the tab's **⋯** menu to empty that tab. A confirmation dialog appears first, and the songs stay in your library.

## Saving and Loading

To keep the whole layout — every holding tank tab and all of your hotkeys — save it as a [show](/docs/shows/) with **Shows → Save** or **Save As…**.

To keep a single tab, such as a pre-show playlist, save it as a **.hld file** from the tab's **⋯** menu:

- **Save Tab to File…** — Saves that tab's song list to a .hld file.
- **Load Tab from File…** — Loads a .hld file into that tab. If the tab already has songs, Mx. Voice asks first.

## Played Counts

A **▶ count** appears next to any song you've played during the current session, so you can see what's been used without removing it from the list. See [Played Counts](/docs/shows/#played-counts).

## Right-Click Menu

Right-click on any song in the holding tank to see a context menu with these options:

- **Play** — Play the song.
- **Edit** — Edit the song's metadata.
- **Remove from Holding Tank** — Remove the song from the list without deleting it from your library.
- **Mark as Unplayed** — Clear the song's played count.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| **Shift+Tab** | Add selected song to the holding tank |
| **Delete** | Remove selected song from the holding tank |
