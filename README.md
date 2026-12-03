# Archivist

Folio (nhentai) and Nexus (HentaiNexus) in one container. One page with a tab for each, one shared library folder.

- **Folio tab**: the Folio dashboard, with its own tags, schedule and settings.
- **Nexus tab**: the Nexus dashboard, with its own login, chips and download delay.
- **Header**: the whole library (every `.cbz`), how many came from Folio, how many from Nexus, and any from other tools. Rescan recounts.

The two apps never share state: if one crashes or is restarted it comes back on its own and the other keeps going.

## Run it

Unraid: use `unraid.xml` (Repository `ghcr.io/valigha/archivist:latest`). Docker Compose: see `docker-compose.yml`. Open `http://<host>:8090/`.

Stop the separate `folio-archivist` and `nexus-archivist` containers first. Settings do not carry over: each app starts fresh in `/app/config/folio` and `/app/config/nexus`. To keep an old setup, copy the old container's `folio.json` or `nexus.json` (and Nexus's `session.json`) into the matching subfolder before starting.

## Settings

Plain names are shared by both apps (`LIBRARY_SPLIT`, `SLEEP_INTERVAL`, `PUID`, `PGID`, `UMASK`, `TZ`). To change one app only, put `FOLIO_` or `NEXUS_` in front: `NEXUS_REQUEST_DELAY_MS=3000` affects Nexus only. App-specific names such as `NHENTAI_TAGS` or `HN_TAGS` also work with the prefix. See `env.example`.

Files in the library: Folio names are `<id> <title>.cbz`. Nexus names are `<id> <title> [HN].cbz`, with the tag `[HN]` at the end, so the two sites' ids never clash and both apps still sort and show titles the same way. Set `FILE_TAG` (shared by both apps) to use a different tag. Older Nexus files named `HN<id> <title>.cbz` are renamed to the new style automatically the first time the container starts (set `RENAME_OLD_FILES=0` to switch that off).

## Remembered login and start after a restart (Nexus)

- The Account box has **Remember my username and password on this server**. If ticked, the login is kept in `credentials.json` in the config folder (plain text, file mode 600, so anyone who can open that folder can read it) and Nexus logs in again by itself when the session ends or the container restarts. **Log out** or **Forget saved password** deletes it. A wrong saved password is tried once, then not again for 10 minutes, so the account is not hammered.
- **After a restart** (own box on the Nexus page, or `NEXUS_AUTO_START_MINUTES`, default 2): if Nexus was running when the container went down, it starts again by itself after that many minutes. If you pressed Stop or Log out before the restart it stays stopped. It needs a remembered login or a session that is still valid. Start, Stop or Cancel on the page override it.

## Browser add-on (Tampermonkey)

Two scripts in `userscripts/` add an **Add** button and an **In library** marker to nhentai.net (Folio) and hentainexus.com (Nexus). Set a key in the container (`LIBRARY_IMPORT_KEY`, one variable for both apps) and put the same key in each script's `DEFAULTS` (or Tampermonkey menu → Library settings). Address: `http://<host>:8090`, with `/folio/...` or `/nexus/...` in front of the API paths as set in the scripts. Nexus must be logged in to accept an add; a logged-out Nexus answers 409 and the button says so.

## Versions and rollback

See `CHANGELOG.md`. Every version has an image tag and a GitHub Release. To go back, set the container's Repository to an older tag, for example `ghcr.io/valigha/archivist:0.1.0`.

## Layout

- `gateway/` — starts both apps, serves the tabbed page, proxies each app under `/folio/` and `/nexus/`
- `apps/folio`, `apps/nexus` — the two apps, vendored from `valigha/folio-archivist` and `valigha/nexus-archivist`
