<p align="center">
  <img src="./docs/assets/aeon-social-preview.jpg" width="640" alt="Aeon loading screen with manhwa covers">
</p>

<p align="center"><strong>Discover Manhwa Through Focused Feeds</strong><br>Use Fan Rank to see which series stand out and decide what to read next.</p>

<p align="center"><strong>V2 Preview</strong><br><a href="https://zerodox9000-eng.github.io/aeon-v2/">Open Aeon V2 Preview</a></p>

<p align="center">
  <a href="https://zerodox9000-eng.github.io/Manhwa_pwa/"><img src="https://img.shields.io/badge/Open%20App-00a9bd?style=flat-square" alt="Open app"></a>
  <a href="https://github.com/zerodox9000-eng/Manhwa_pwa"><img src="https://img.shields.io/badge/Source-20232a?style=flat-square&logo=github&logoColor=white" alt="Source code"></a>
  <a href="https://www.reddit.com/u/ZERO_DOX/"><img src="https://img.shields.io/badge/Creator-ZERO__DOX-20232a?style=flat-square&logo=reddit&logoColor=white" alt="Creator profile"></a>
</p>

<p align="center"><strong>App link:</strong> <a href="https://zerodox9000-eng.github.io/Manhwa_pwa/">https://zerodox9000-eng.github.io/Manhwa_pwa/</a></p>

<p align="center">
  <img src="./docs/assets/aeon-home-discover-top-1.jpg" width="360" alt="Aeon Home showing the Discover Top 1% feed">
</p>

<p align="center">Browse rule-based feeds, personal collections, and title details from one local catalogue.</p>

## About

Aeon organizes a large manhwa catalogue into feeds that can be browsed and customized. It supports rule-based discovery, fixed personal collections, title and creator search, detailed title pages, and portable JSON backups. No account is required.

## Features

- Swipe between feeds while retaining each feed's position.
- Create rule-based feeds with tags, dates, status, chapters, audience ranges, and layered sorting.
- Build fixed collections in MY LIST and arrange their titles manually or automatically.
- Organize feeds into reorderable segments and choose which segments appear on Home.
- Search primary titles, aliases, word fragments in any order, and creator names.
- Search within a feed while preserving each title's original feed rank.
- Follow recent popularity milestones, status changes, and chapter updates.
- View synopses, creators, publication details, chapters, tags, audience statistics, and source links.
- Share individual feeds by link or JSON, merge imported feeds and segments, and export full backups.

## LIST and MY LIST

**LIST** contains dynamic feeds. Their membership updates from saved rules as the catalogue changes.

**MY LIST** contains fixed collections. Titles remain in the collection until they are manually added or removed. Display filters and sorting do not change membership.

Both libraries use segments for ordering and Home visibility.

## Updates

Updates records recent catalogue changes in three views:

- **Popularity Milestones** shows titles that have reached Deep Cut, Underground, Upcoming, Mainstream, or Top 1%.
- **Status Changes** shows moves between Releasing, Hiatus, and Completed.
- **Chapter Updates** shows recent chapter-count increases.

Tap a card to open its title details. Hold a card to select the title for MY LIST. Double-tap the Updates header to search the page by title.

<p align="center"><img src="./docs/assets/aeon-updates-popularity.jpg" width="320" alt="Aeon popularity milestones"><br>Popularity Milestones</p>

<p align="center"><img src="./docs/assets/aeon-updates-status.jpg" width="320" alt="Aeon status changes"><br>Status Changes</p>

<p align="center"><img src="./docs/assets/aeon-updates-chapters.jpg" width="320" alt="Aeon chapter updates"><br>Chapter Updates</p>

## Screenshots

<p align="center"><img src="./docs/assets/aeon-library.jpg" width="360" alt="Aeon feed library"><br>Feeds</p>

<p align="center"><img src="./docs/assets/aeon-search.jpg" width="360" alt="Aeon catalogue search"><br>Search</p>

<p align="center"><img src="./docs/assets/aeon-details.jpg" width="300" alt="Aeon title details"><br>Title details</p>

<p align="center"><img src="./docs/assets/aeon-settings-2026-09.jpg" width="360" alt="Aeon settings"><br>Settings</p>

## Fan Rank

Fan Rank compares favourites with popularity, adjusts for confidence at different audience sizes, and ranks the result as a percentile across AniList-mapped manhwa with the required statistics. It provides engagement context rather than another measure of raw popularity.

## Local data

Feeds, MY LIST collections, segments, display settings, and the last app position are stored in the browser. Sensitive catalogue areas remain hidden until enabled in Settings. A JSON backup can move or restore the complete setup.

## Data sources

<p>
  <a href="https://mangabaka.dev/"><img src="https://img.shields.io/badge/MangaBaka-0b7285?style=flat-square" alt="MangaBaka"></a>
  <a href="https://anilist.co/"><img src="https://img.shields.io/badge/AniList-2563eb?style=flat-square" alt="AniList"></a>
  <a href="https://www.mangaupdates.com/"><img src="https://img.shields.io/badge/MangaUpdates-7c3aed?style=flat-square" alt="MangaUpdates"></a>
  <a href="https://www.anime-planet.com/"><img src="https://img.shields.io/badge/Anime--Planet-e11d48?style=flat-square" alt="Anime-Planet"></a>
</p>

MangaBaka supplies the main catalogue, covers, publication details, links, and tag hierarchy. AniList supplies audience statistics for mapped titles. MangaUpdates and Anime-Planet are linked when available.

Aeon is independent and is not affiliated with these services or with the publishers and creators represented in the catalogue.

## Project

Aeon is an open-source project created and maintained by [ZERO_DOX](https://www.reddit.com/u/ZERO_DOX/). Its catalogue and daily data pipeline are maintained in [`zerodox9000-eng/manhwa_db`](https://github.com/zerodox9000-eng/manhwa_db).

Contributor guidance is available in [AGENTS.md](./AGENTS.md), with a concise frontend handoff in [docs/frontend-agent-notes.md](./docs/frontend-agent-notes.md).

## License

Aeon is available under the [MIT License](./LICENSE).
