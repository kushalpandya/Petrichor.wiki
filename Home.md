# Petrichor

This guide will help you get started with setting up Petrichor!

**Note:** Screenshots may be outdated, but overall feature details are still kept up-to-date.

## Table of Contents

- [Installation](#installation)
  - [System Requirements](#system-requirements)
  - [Manual Installation](#manual-installation)
  - [Installing via Homebrew](#installing-via-homebrew)
- [Adding Music Folders](#adding-music-folders)
- [Getting Familiar with the Interface](#getting-familiar-with-the-interface)
  - [Home Tab](#home-tab)
  - [Library Tab](#library-tab)
  - [Playlists Tab](#playlists-tab)
  - [Folders Tab](#folders-tab)
  - [Player Controls](#player-controls)
  - [Equalizer](#equalizer)
- [Tracks View](#tracks-view)
  - [Customizing Columns & Layout](#customizing-columns--layout)
  - [Context Menu Actions](#context-menu-actions)
- [Settings](#settings)
  - [General Settings](#general-settings)
  - [Library Settings](#library-settings)
  - [About](#about)

## Installation

### System Requirements

- **macOS 14.0** (Sonoma) or later
- Apple Silicon (M series chips) or Intel processor

### Manual Installation

- Go to [Releases](https://github.com/kushalpandya/Petrichor/releases) and download the latest `.dmg`.
- Open the it and drag the app icon into the Applications folder.
- In Applications, right-click **Petrichor > Open**.

### Installing via Homebrew

```bash
brew install --cask petrichor
```

<img width="769" alt="SCR-20250812-qhqg" src="https://github.com/user-attachments/assets/86c0ed30-29c6-45b4-ae25-15980858e789" />

## Adding Music Folders

Petrichor supports over 20 audio file formats and should handle most of your audio files without problems.

When you launch Petrichor for the first time, you'll be presented with a view
to add Folders to library using `Add Music Folder` button

<img width="734" alt="SCR-20250812-qgph" src="https://github.com/user-attachments/assets/92216190-6238-40a8-bf19-0317e9ee1ba6" />

Once the folder(s) are added, app will start scanning your folders where it;

- Scans through all the available tracks, identifying supported ones
- Extracts metadata including title, artist, album, genre, year, and album artwork
- Sets up music database with the extracted information
- Finally, loads up music library at the end of scanning

<img width="629" alt="SCR-20250812-qgvk" src="https://github.com/user-attachments/assets/e2e138f6-2ef6-4f17-84dc-4a2eb9c34270" />

In case your folders include files that are not supported by Petrichor yet or failures
to scan certain files, app will notify you about the same at the end of scanning.

<img width="590" alt="image" src="https://github.com/user-attachments/assets/c44ab6e6-29a7-4873-8f61-c2d158f040b4" />

## Getting Familiar with the Interface

Once you're presented with your music library at the end of scanning your folders, you'll
see app window that includes various elements.

### Home Tab

The Home tab is your music dashboard, featuring:

- Discover - Contains list of tracks you've never played (or played a long time ago)
- Tracks - List of all the tracks present in your library
- Artists - List of individual Artists
- Albums - List of individual Albums
- Pinned items - Anything you've pinned to Home, by default you'll see some of the playlists pinned here

<img width="391" alt="SCR-20250812-qkgn" src="https://github.com/user-attachments/assets/53501ef3-d1f4-4a2d-a8b6-a61e6bf974c1" />

### Library Tab

The Library tab provides organized view to access to your music, here you have more granular
access to your tracks by categorizing it using various categories like following;

- **Artists** - All artists in your library
- **Albums** - Complete album listing
- **Genres** - Music organized by genre
- **Years** - Browse by release year
- **Decades** - Group by decade
- **Composers** - Classical music organization

You can filter list of items, or pin them to home by right clicking any item


![Library Sidebar](https://github.com/user-attachments/assets/497b1948-734e-4ccb-9c4a-47d1030047eb)

### Playlists Tab

The Playlists tab provides you ability to create custom playlists, additionally, it includes
3 specialized playlists by default;

- **Favorites** - Tracks you've marked with a ⭐
- **Top 25 Most Played** - Your most frequently played songs (5+ plays)
- **Top 25 Recently Played** - Songs played in the last week

<img width="375" alt="SCR-20250812-qmxw" src="https://github.com/user-attachments/assets/01124523-270c-41f5-a181-8e0689991e0c" />

#### Creating Playlists

To create custom

1. Click the **"+"** button in the Playlists section
2. Provide playlist name in the dialog that shows up
3. Click `Add songs` button and then once sheet opens, search for tracks you want to add.

- You can add multiple tracks by searching using various keywords and adding tracks

<img width="696" alt="SCR-20250812-qofv" src="https://github.com/user-attachments/assets/804f2c5c-f520-4f62-9618-0c7bc61dbc14" />

### Folders Tab

If your music files are organized via a specific folder structure and you prefer
to browse it via the same, you can do that from Folders tab.

> **Note:** The Folders tab is hidden by default. Enable it via **View → Show Folders Tab**

Your added folders are directly accessible from the sidebar and can be expanded on click,
in case a folder includes tracks list, it'll show up when that folder itself is selected.

![Folders Tab](https://github.com/user-attachments/assets/1a812091-9a26-4746-883a-2f00568be2bf)

### Player Controls

The player bar at the bottom provides traditional playback controls along with
ability to;

- Wiew track information by clicking album art
- Adding track to favorites by clicking ⭐
- Opening current playback queue

<img width="1209" alt="SCR-20250812-rnfn" src="https://github.com/user-attachments/assets/3b141245-d765-4d0f-b544-40d1b37ab40b" />

### Equalizer

You can control audio effects using Equalizer, and it can be opened from Window menu of the app, or by pressing keyboard shortcut <kbd>⌘</kbd>+<kbd>⌥</kbd>+<kbd>E</kbd>.

The Equalizer includes support for;

- Adjustable Preamp
- 10-band gain values
- Stereo Widening
- Includes 23 presents

Besides presents, you can also maintain a custom setting of gains as you like.

<img width="612" alt="Equalizer UI" src="https://github.com/user-attachments/assets/dbe26bcd-acf9-488e-86dc-f81ce244944e" />


The playback can also be controlled via keyboard shortcuts as follows;

- <kbd>Space</kbd> - Play/Pause
- <kbd>⌘</kbd>+<kbd>→</kbd> - Next track
- <kbd>⌘</kbd>+<kbd>←</kbd> - Previous track
- <kbd>⇧</kbd>+<kbd>⌘</kbd>+<kbd>→</kbd> - Seek Forward
- <kbd>⇧</kbd>+<kbd>⌘</kbd><kbd>←</kbd> - Seek Backward
- <kbd>⌘</kbd>+<kbd>↑</kbd> - Increase Volume
- <kbd>⌘</kbd>+<kbd>↓</kbd> - Decrease Volume

## Tracks View

### Customizing Columns & Layout

You can hide/show columns by right-clicking column headers, and can also rearrange columns by dragging around the header of that column:

<img width="1165" alt="Tracks View Header Context Menu" src="https://github.com/user-attachments/assets/a23c63a3-4f20-4b4b-b165-7f0449e7b609" />

You can order tracks by different attributes and even expand or collapse rows (collapsing hides album art) using menu in the header:

<img width="1315" alt="Tracks View Sorting and Sizing" src="https://github.com/user-attachments/assets/c94a1cf8-f388-40bd-8636-03da93d7b079" />

### Context Menu Actions

Right-click any track to access:

- **Play** - Playing the track
- **Play Next** - Queue track after current
- **Add to Queue** - Add to end of playback queue
- **Show info** - View track details in the sidebar
- **Reveal in Finder** - Open Finder and view track file
- **Go to** - Pin-point selected to list of tracks in Library tab based on selected context
- **Add to playlist** - Add track to selected playlist
- **Add/remove to/from Favorites** - Adding track to (or remove from) Favorites

<img width="859" alt="SCR-20250812-rswq" src="https://github.com/user-attachments/assets/ff4751e6-5f1a-4315-90a9-41e93b7933f6" />

## Settings

Access settings via **Petrichor → Settings** or <kbd>⌘</kbd>+<kbd>,</kbd>

### General Settings

- **Behaviour**
  - **Start at Login** - Start Petrichor when macOS starts
  - **Keep running in menubar on close** - Keep Petrichor running in the background even when app window is closed
  - **Hide duplicate songs** - Prevent duplicate tracks from showing up in library
  - **Check for updates automatically** - Keep Petrichor up-to-date with new releases
- **Appearance**
  - **Color mode** - Set dark mode to be manual or automatic
  - **Show folders tab in main window** - Show Folders tab to browse library using folder structure as present in filesystem
- **Library**
  - **Auto-scan library every** - Auto-scan added library folders for updates based on selected intervals
  - **Refresh Discover every** - Refresh songs showed in Discover section based on selected intervals
  - **Number of Discover tracks** - Total tracks to include in Discover section

### Library Settings

Adding or removing library folders, refreshing added folders or reset library data

### About

View app information:

- Current version and build number
- Library statistics
- Useful links

## Getting Help

- [**GitHub Issues**](https://github.com/kushalpandya/Petrichor/issues) - Report bugs or request features
- [**Discussions**](https://github.com/kushalpandya/Petrichor/discussions) - Join the community conversation or ask questions about the app

_Last updated for Petrichor version 1.0.0_
