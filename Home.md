# Petrichor

This guide will help you get started with setting up Petrichor!

## Table of Contents

- [Petrichor](#petrichor)
  - [Table of Contents](#table-of-contents)
  - [Installation](#installation)
    - [System Requirements](#system-requirements)
    - [Manual Installation](#manual-installation)
    - [Installing via Homebrew](#installing-via-homebrew)
  - [Adding Music Folders](#adding-music-folders)
  - [Getting Familiar with the Interface](#getting-familiar-with-the-interface)
    - [Home Tab](#home-tab)
    - [Library Tab](#library-tab)
    - [Playlists Tab](#playlists-tab)
      - [Creating Playlists](#creating-playlists)
      - [Importing \& Exporting Playlists](#importing--exporting-playlists)
    - [Folders Tab](#folders-tab)
    - [Player Controls](#player-controls)
    - [Track Info \& Lyrics](#track-info--lyrics)
    - [Equalizer](#equalizer)
  - [Tracks View](#tracks-view)
    - [Customizing Columns \& Layout](#customizing-columns--layout)
    - [Sort \& Display Options](#sort--display-options)
    - [Context Menu Actions](#context-menu-actions)
    - [Multi-Select](#multi-select)
  - [Settings](#settings)
    - [General Settings](#general-settings)
    - [Library Settings](#library-settings)
    - [Online Settings](#online-settings)
    - [About](#about)
  - [Keyboard Shortcuts](#keyboard-shortcuts)
  - [Getting Help](#getting-help)

## Installation

### System Requirements

- **macOS 14.0** (Sonoma) or later
- Apple Silicon (M series chips) or Intel processor

### Manual Installation

- Go to [Releases](https://github.com/kushalpandya/Petrichor/releases) and download the latest `.dmg`.
- Open it and drag the app icon into the Applications folder.
- In Applications, right-click **Petrichor > Open**.

### Installing via Homebrew

```bash
brew install --cask petrichor
```

<img width="769" alt="Petrichor installer" src="images/manual-installation.png" />

## Adding Music Folders

Petrichor supports 20+ audio file formats — MP3, AAC/M4A, ALAC, FLAC, WAV, AIFF, Ogg Vorbis, Opus, Monkey's Audio (APE), Musepack, WavPack, DSD, and more — and should handle most of your audio files without problems.

When you launch Petrichor for the first time, you'll be presented with a view to add Folders to your library using the `Add Music Folder` button.

<img width="734" alt="First launch - add music folder" src="https://github.com/user-attachments/assets/92216190-6238-40a8-bf19-0317e9ee1ba6" />

Once the folder(s) are added, the app will start scanning your folders where it;

- Scans through all the available tracks, identifying supported ones
- Extracts metadata including title, artist, album, genre, year, and album artwork
- Sets up the music database with the extracted information
- Loads up your music library at the end of scanning

Starting from v1.4, the initial scan runs in the background so the app is ready to use almost immediately on first launch — your library will keep growing as more tracks are processed.

<img width="629" alt="Scanning library" src="https://github.com/user-attachments/assets/e2e138f6-2ef6-4f17-84dc-4a2eb9c34270" />

In case your folders include files that are not yet supported by Petrichor or some tracks failed to scan, the app will notify you about it at the end of scanning.

<img width="590" alt="Unsupported files notification" src="https://github.com/user-attachments/assets/c44ab6e6-29a7-4873-8f61-c2d158f040b4" />

## Getting Familiar with the Interface

Once you're presented with your music library at the end of scanning your folders, you'll see the app window that includes various elements.

### Home Tab

The Home tab is your music dashboard, featuring:

- **Discover** — A rotating set of tracks you've never played (or played a long time ago). You can refresh this list manually any time using the refresh icon next to the section title, or rely on the automatic refresh interval set in [Library settings](#library-settings).
- **Tracks** — A list of all the tracks present in your library
- **Artists** — A flat listing of every artist
- **Albums** — A flat listing of every album
- **Pinned items** — Anything you've pinned to Home. By default you'll see some of the playlists pinned here, but you can pin individual artists, albums, decades, genres, or playlists from their context menus.

![Home tab](images/home-tab.png)

### Library Tab

The Library tab provides an organized view of your music. Here you have more granular access to your tracks by categorizing them using one of the following:

- **Artists** — All artists in your library
- **Albums** — Complete album listing, with sorting by year or date added
- **Genres** — Music organized by genre
- **Years** — Browse by release year
- **Decades** — Group by decade
- **Composers** — Classical music organization

Switch between categories using the picker in the top-left of the sidebar. You can filter the list of items, or pin them to Home by right-clicking any item in the sidebar.

![Library tab](images/library-tab.png)

### Playlists Tab

The Playlists tab lets you create and manage your own playlists. Out of the box, it includes three specialized smart playlists:

- **Favorites** — Tracks you've marked with a ⭐
- **Top 25 Most Played** — Your most frequently played songs
- **Top 25 Recently Played** — Songs you've played in the last week

![Playlists tab](images/playlists-tab.png)

#### Creating Playlists

To create a custom playlist:

1. Click the **"+"** button in the Playlists section
2. Provide a playlist name in the dialog that shows up
3. Click `Add songs` and search for tracks you want to add — you can add multiple tracks by searching using various keywords and adding them one by one

<img width="696" alt="Create playlist sheet" src="https://github.com/user-attachments/assets/804f2c5c-f520-4f62-9618-0c7bc61dbc14" />

#### Importing & Exporting Playlists

Petrichor can import and export `.m3u` / `.m3u8` playlists. The actions are available from the **File** menu, and from the `…` (more) menu next to a custom playlist in the sidebar. Imported playlists with relative track paths are resolved against your watched library folders.

### Folders Tab

If your music files are organized in a specific folder structure and you'd prefer to browse them that way, you can do so from the Folders tab.

> **Note:** The Folders tab can be hidden via **Settings → General → Show folders tab in main window** if you prefer a cleaner toolbar.

Your added folders are directly accessible from the sidebar and can be expanded on click. When a folder includes tracks directly, they show up when that folder is selected.

![Folders tab](images/folders-tab.png)

### Player Controls

The player bar at the bottom provides traditional playback controls along with the ability to:

- View track information by clicking the album art (opens the [Track Info & Lyrics](#track-info--lyrics) sidebar)
- Toggle favorite for the playing track by clicking the ⭐
- Open the current playback queue
- Toggle shuffle and repeat (off / repeat one / repeat all)

![Player bar](images/player-bar.png)

### Track Info & Lyrics

Clicking the album art on the player bar — or **Show Info** from a track's context menu — opens the Track Info sidebar. It surfaces metadata like album, album artist, track number, disc number, genre, composer, release date, lossless format details, and your favorite state. If the playing track has lyrics — either embedded in the file or available as a sidecar `.lrc` / `.srt` file — they show up in this sidebar as well, and synchronized lyrics scroll along with playback.

Starting from v1.4, Petrichor can also fetch lyrics from the internet automatically when none are embedded. Toggle this from [Online settings](#online-settings).

| Track Information | Lyrics |
|---|---|
| ![Track info sidebar](images/track-info.png) | ![Lyrics](images/track-lyrics.png) |

### Equalizer

Audio effects are controlled from the Equalizer, which can be opened from the **Window** menu or via <kbd>⌘</kbd>+<kbd>⌥</kbd>+<kbd>E</kbd>.

The Equalizer includes:

- An adjustable Preamp
- A 10-band parametric EQ (32 Hz – 16 kHz)
- A Stereo Widening effect
- 23 built-in presets

Beyond the presets, you can save and tweak a custom configuration of gains. Petrichor remembers whether the EQ was enabled across app relaunches.

![Equalizer UI](images/equalizer.png)

## Tracks View

### Customizing Columns & Layout

You can hide or show columns by right-clicking the column headers, and rearrange columns by dragging them around. Available columns include `#`, `★` (favorite), `Disc`, `Filename`, `Title`, `Artist`, `Genre`, `Album`, `Year`, `Composer`, `Date Added`, and `Duration`.

![Column header context menu](images/column-header-menu.png)

### Sort & Display Options

The sort/display button on the top-right of the tracks header lets you change how the list is sorted (by title, artist, album, year, duration, date added, favorite, etc.), the sort order (ascending or descending), and the row size (Expanded — with album art — or Compact).

![Sort and display options](images/sort-display-menu.png)

### Context Menu Actions

Right-click any track to access:

- **Play** — Play the track immediately
- **Play Next** — Queue the track right after the currently playing one
- **Add to Queue** — Add to the end of the playback queue
- **Show Info** — View track details in the sidebar
- **Reveal in Finder** — Open Finder and select the track file
- **Go to** — Jump to the selected track in the Library tab based on chosen context (artist, album, etc.)
- **Add to Playlist** — Add the track to a selected playlist
- **Add to Favorites** / **Remove from Favorites** — Toggle favorite state

![Track context menu](images/track-context-menu.png)

### Multi-Select

You can multi-select tracks in any list (with <kbd>⌘</kbd>+click for individual selection or <kbd>⇧</kbd>+click for range selection) and apply actions like adding to playlists, queueing, or favoriting in bulk via the right-click menu.

## Settings

Access settings via **Petrichor → Settings…** or <kbd>⌘</kbd>+<kbd>,</kbd>

### General Settings

![General settings](images/settings-general.png)

- **Behavior**
  - **Start at login** — Start Petrichor when macOS starts
  - **Keep running in menubar on close** — Keep Petrichor running in the background even when the app window is closed
  - **Hide duplicate songs** — Prevent duplicate tracks from showing up in the library (requires app relaunch)
  - **Check for updates automatically** — Keep Petrichor up-to-date with new releases
- **Appearance**
  - **Color mode** — Light, Dark, or Auto (follows system)
  - **Show folders tab in main window** — Show or hide the Folders tab in the toolbar
  - **Use album artwork colors in backgrounds** — Tint backgrounds (e.g. playlist headers, the player bar) with colors derived from the active album artwork

### Library Settings

![Library settings](images/settings-library.png)

- **Discover & Scanning**
  - **Refresh added folders for changes** — How often Petrichor re-scans watched folders for new/changed files (e.g. on app launch, every hour, daily, manually)
  - **Refresh Discover tracks** — How often the Discover list rotates
  - **Number of Discover tracks** — Total tracks to include in the Discover section
- **Watched Folders**
  - **Refresh added library folders for updates** — Manually trigger a rescan of all watched folders. Hold <kbd>⌘</kbd> while clicking **Refresh** on an individual folder to force a full metadata rescan.
  - **Optimize library database** — Compact and re-index the underlying database for faster queries
  - **Folders (n)** — Expand to see and manage every watched folder. Use **Add Folder** to add a new one, or use the row-level controls to refresh or remove a single folder.
  - **Reset all library data** — Wipe the library database and start over

### Online Settings

![Online settings](images/settings-online.png)

- **Last.fm**
  - Connect your Last.fm account to enable scrobbling
  - **Enable scrobbling** — Submit plays to Last.fm as you listen
  - **Sync favorites as Loved tracks** — Mirror Petrichor's favorites with Last.fm "Loved" status
- **Lyrics & Metadata**
  - **Fetch lyrics from internet when unavailable** — Automatically download lyrics for tracks that don't have embedded or sidecar lyrics
  - **Fetch artist image and bio from internet** — Pull artist artwork and biographies for richer artist views

### About

View app information:

- Current version and build
- Library statistics (folders, tracks, artists, albums, total duration)
- Useful links — Website, Help, License, App Data, Acknowledgements

![About](images/settings-about.png)

## Keyboard Shortcuts

Playback can be controlled via these keyboard shortcuts (also discoverable in the **Playback** menu):

- <kbd>Space</kbd> — Play / Pause
- <kbd>⌘</kbd>+<kbd>→</kbd> — Next track
- <kbd>⌘</kbd>+<kbd>←</kbd> — Previous track
- <kbd>⇧</kbd>+<kbd>⌘</kbd>+<kbd>→</kbd> — Seek forward
- <kbd>⇧</kbd>+<kbd>⌘</kbd>+<kbd>←</kbd> — Seek backward
- <kbd>⌘</kbd>+<kbd>↑</kbd> — Increase volume
- <kbd>⌘</kbd>+<kbd>↓</kbd> — Decrease volume
- <kbd>⌘</kbd>+<kbd>⌥</kbd>+<kbd>E</kbd> — Open Equalizer
- <kbd>⌘</kbd>+<kbd>,</kbd> — Open Settings
- <kbd>⌘</kbd>+<kbd>W</kbd> — Close window (app keeps running in the menubar if enabled)

## Getting Help

- [**GitHub Issues**](https://github.com/kushalpandya/Petrichor/issues) — Report bugs or request features
- [**Discussions**](https://github.com/kushalpandya/Petrichor/discussions) — Join the community conversation or ask questions about the app

_Last updated for Petrichor version 1.5_
