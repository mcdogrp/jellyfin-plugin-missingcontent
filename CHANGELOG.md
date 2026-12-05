# Changelog — Missing Content by McDonaldGroup

Versions are `MAJOR.MINOR.BUILD.0`. Every update bumps BUILD unless it's marked as a minor or major release.
The first line under the newest version is shown in Jellyfin's plugin details.

## 1.0.19.0
- Hide individual episodes: each missing episode has an eye icon that hides it or shows it again
- Hidden episodes stay on the card (dimmed) so they can be un-hidden, but are left out of every count, the CSV export and the placeholder episodes in Jellyfin

## 1.0.18.0
- New opt-in setting to show missing TV episodes inside Jellyfin's own season views (Settings → Show in Jellyfin's TV views)
- Placeholder episodes and seasons are added after each scan, follow your specials, unaired, grace and ignore settings, and disappear once the real episode is added
- "Remove all placeholder episodes" button to clean them up at any time

## 1.0.17.0
- About tab redesigned to match Media Analysis: banner logo, details table (version, last scan, counts) and a two-column layout
- Generic examples instead of real titles; website link now goes to mcdonaldgroup.ca/jellyfin
- New "Install new versions automatically" setting (Settings → Updates); off by default, so auto-update is opt-in

## 1.0.16.0
- Built-in plugin repository so Jellyfin's plugin page shows McDonaldGroup as the developer (setup in Settings → Plugin repository)

## 1.0.15.0
- Plugin page "Settings" button now opens the Settings tab; Configuration tab renamed to Settings
- Plugin description now mentions movies

## 1.0.14.0
- New plugin icon in Jellyfin's plugin library; About tab uses the same logo
- New version numbering (1.0.BUILD.0), with older releases renumbered below

## 1.0.13.0 (was 2.2)
- About tab rewritten for TV Shows and Movies, plus privacy note

## 1.0.12.0 (was 2.1)
- Scan progress shown on both TV Shows and Movies tabs, with the current step

## 1.0.11.0 (was 2.0)
- Dashboard renamed to TV Shows; new Movies tab for missing movies in collections

## 1.0.10.0 (was 1.9)
- Missing episodes shown as tiles with the air date under each title

## 1.0.9.0 (was 1.8)
- Click an episode code to copy "Series S01E01"

## 1.0.8.0 (was 1.7)
- Hide complete shows filter

## 1.0.7.0 (was 1.6)
- Redesigned search, sort and filter bar

## 1.0.6.0 (was 1.5)
- About tab

## 1.0.5.0 (was 1.4)
- Collapsible sections

## 1.0.4.0 (was 1.3)
- Favourites section; Active / Ended status tags

## 1.0.3.0 (was 1.2)
- Dashboard and Configuration tabs

## 1.0.2.0 (was 1.1)
- Watch-based sorting and Behind-on-newest-season filter

## 1.0.1.0 (was 1.0)
- First release: TV scan against TMDb with dashboard
