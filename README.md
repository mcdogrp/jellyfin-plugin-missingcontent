# Missing Content for Jellyfin — by McDonaldGroup

![Missing Content](assets/thumb.jpg)

Missing Content checks your Jellyfin library against The Movie Database (TMDb) and shows what you don't have yet:

- **TV Shows** — every missing episode and whole missing season, with **Active / Ended** tags, a **Behind on newest season** warning, and sorting by how much each show is watched.
- **Movies** — films you're missing from the collections you've started (e.g. a three-film collection where you only own the first two).
- **Favourites first**, search and filters, click-to-copy (`Series Name S02E05`, `Movie Title (Year)`), CSV export, and a nightly scan with live progress.

Requires **Jellyfin 10.11** and a free [TMDb API key](https://www.themoviedb.org/settings/api).

## Install (recommended): add the McDonaldGroup repository
1. In Jellyfin go to **Dashboard → Plugins → Repositories** and click **+**.
2. Name: `McDonaldGroup` — URL:
   ```
   https://raw.githubusercontent.com/mcdogrp/jellyfin-plugin-missingcontent/main/manifest.json
   ```
3. Open **Catalog**, find **Missing Content**, click **Install**, then restart Jellyfin.

Jellyfin will offer new versions automatically from then on.

## Install manually
1. Download the newest zip from [`releases/`](releases/).
2. In Jellyfin's `plugins` folder create a folder named `MissingContent_<version>` (e.g. `MissingContent_1.0.18.0`) and unzip into it
   (Docker *linuxserver* image: `<config>/data/plugins`, official image: `<config>/plugins`, native: `/var/lib/jellyfin/plugins`).
3. Restart Jellyfin.

## First run
**Dashboard → Plugins → Missing Content → Settings**: paste your TMDb key, save, then click **Scan now**.

## Privacy
Everything stays on your server. The only outside service contacted is TMDb, using your own API key.

---
This product uses the TMDB API but is not endorsed or certified by TMDB. Not affiliated with the Jellyfin project.
© McDonaldGroup — [mcdonaldgroup.ca/jellyfin](https://mcdonaldgroup.ca/jellyfin)
