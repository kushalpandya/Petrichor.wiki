# Petrichor

This guide will help you get started with setting up Petrichor!

## Table of Contents

- [Installation](#installation)
  - [System Requirements](#system-requirements)
  - [Installing via Homebrew](#installing-via-homebrew)
  - [Manual Installation](#manual-installation)
- [Adding Music Folders](#adding-music-folders)
- [Getting Familiar with the Interface](#getting-familiar-with-the-interface)
  - [Home Tab](#home-tab)
  - [Library Tab](#library-tab)
  - [Playlists Tab](#playlists-tab)
  - [Folders Tab](#folders-tab)
  - [Player Controls](#player-controls)
- [Track Views and Layouts](#track-views-and-layouts)
  - [View Types](#view-types)
  - [Context Menu Actions](#context-menu-actions)
- [Settings](#settings)
  - [General Settings](#general-settings)
  - [Library Settings](#library-settings)
  - [About](#about)

## Installation

### System Requirements

- **macOS 14.0** (Sonoma) or later
- Apple Silicon (M1/M2/M3) or Intel processor

### Installing via Homebrew (recommended)

```bash
# Add the tap
brew tap kushalpandya/tap

# Install Petrichor
brew install --cask petrichor
```

> **Note:** Once a stable release is ready, Petrichor will be available through the official Homebrew repository.

### Manual Installation

1. Visit the [Releases](https://github.com/kushalpandya/Petrichor/releases) page
2. Download and open the `.dmg` file
3. Drag the Petrichor app icon to your Applications folder
4. Right-click on Petrichor in Applications and select "Open" for the first launch

<img width="769" height="529" alt="SCR-20250812-qhqg" src="https://github.com/user-attachments/assets/86c0ed30-29c6-45b4-ae25-15980858e789" />

## Adding Music Folders

Petrichor supports MP3, M4A, WAV, AAC, AIFF, and FLAC file formats.

When you launch Petrichor for the first time, you'll be presented with a view
to add Folders to library using `Add Music Folder` button

<img width="734" height="752" alt="SCR-20250812-qgph" src="https://github.com/user-attachments/assets/92216190-6238-40a8-bf19-0317e9ee1ba6" />

Once the folder(s) are added, app will start scanning your folders where it;

- Scans through all the available tracks, identifying supported ones
- Extracts metadata including title, artist, album, genre, year, and album artwork
- Sets up music database with the extracted information
- Finally, loads up music library at the end of scanning

<img width="629" height="631" alt="SCR-20250812-qgvk" src="https://github.com/user-attachments/assets/e2e138f6-2ef6-4f17-84dc-4a2eb9c34270" />

In case your folders include files that are not supported by Petrichor yet or failures
to scan certain files, app will notify you about the same at the end of scanning.

<img width="521" height="310" alt="SCR-20250812-qirs" src="https://github.com/user-attachments/assets/06f15c5c-0c8a-4dcf-9d57-f9078ff48565" />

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

<img width="391" height="569" alt="SCR-20250812-qkgn" src="https://github.com/user-attachments/assets/53501ef3-d1f4-4a2d-a8b6-a61e6bf974c1" />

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

<img width="375" height="569" alt="SCR-20250812-qmxw" src="https://github.com/user-attachments/assets/01124523-270c-41f5-a181-8e0689991e0c" />

#### Creating Playlists

To create custom

1. Click the **"+"** button in the Playlists section
2. Provide playlist name in the dialog that shows up
3. Click `Add songs` button and then once sheet opens, search for tracks you want to add.

- You can add multiple tracks by searching using various keywords and adding tracks

<img width="696" height="795" alt="SCR-20250812-qofv" src="https://github.com/user-attachments/assets/804f2c5c-f520-4f62-9618-0c7bc61dbc14" />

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


The playback can also be controlled via keyboard shortcuts as follows;

- <kbd>Space</kbd> - Play/Pause
- <kbd>⌘</kbd>+<kbd>→</kbd> - Next track
- <kbd>⌘</kbd>+<kbd>←</kbd> - Previous track
- <kbd>⇧</kbd>+<kbd>⌘</kbd>+<kbd>→</kbd> - Seek Forward
- <kbd>⇧</kbd>+<kbd>⌘</kbd><kbd>←</kbd> - Seek Backward
- <kbd>⌘</kbd>+<kbd>↑</kbd> - Increase Volume
- <kbd>⌘</kbd>+<kbd>↓</kbd> - Decrease Volume

## Track Views and Layouts

### View Types

Petrichor offers three layouts for listing tracks;

- **Table** - Multi-column table layout with support for sorting by columns along with rearranging and toggling columns.
- **List** - Basic list showing essential track information with ability to sort list alphabetically.
- **Grid** - Grid of tracks with focus on large album art showing basic track details.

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

<img width="859" height="658" alt="SCR-20250812-rswq" src="https://github.com/user-attachments/assets/ff4751e6-5f1a-4315-90a9-41e93b7933f6" />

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
