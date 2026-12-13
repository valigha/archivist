# Changelog

Every version is kept as its own image tag and GitHub Release, so you can go back to an earlier one.
`latest` always points at the newest build. Pin Unraid to a version to freeze it.

| Unraid Repository | Meaning |
| --- | --- |
| `ghcr.io/valigha/archivist:latest` | newest, may change |
| `ghcr.io/valigha/archivist:1.0.0` | that version, frozen |
| `ghcr.io/valigha/archivist:v1.0.0` | same image, `v` prefix |

To roll back: Unraid → Docker → edit the container → set **Repository** to the older version tag → Apply.

## 1.0.0

- First stable release. The code is the same as 0.9.4; only the version number changes. Roll back to `0.9.4` if needed
- What 1.0 contains: one container with Folio and Nexus on tabs and one shared library with a counts box; Pause / Resume and a saved search page in both apps; the Nexus tag at the end of the file name (`<id> <title> [HN].cbz`); Tampermonkey scripts for both sites with the `LIBRARY_IMPORT_KEY` field; manual adds that override the blacklist (the tag safety check always stays on); Nexus waits for a lost connection (1, 2, 3 ... minutes) and for Cloudflare challenges (20, 40, 60 ... minutes, up to 2 hours); Nexus can remember the login and starts by itself after a restart

## 0.9.4

- **Nexus waits out a Cloudflare challenge instead of ending the cycle.** When the site answers with its "Just a moment" check (a 403/503 with `cf-mitigated: challenge`, or the check page itself), Nexus waits 20 minutes, then 40, 60 and so on up to 2 hours for each challenge in a row, and asks again for the same page. It does not skip the book or search page. A good answer starts the count over and logs `Cloudflare is no longer challenging this server`. Pause then Resume tries again now and restarts at 20 minutes; Stop cancels
- **The log now says what Cloudflare sent**: whether it was a search page, a book page or a download, the HTTP status, the `cf-mitigated` header, the `cf-ray` id (useful if you ever contact the site) and whether the server was logged in. The dashboard shows the countdown with the reason
- The archivist still cannot pass a challenge itself; this only waits for it to go away. Covers search pages, book pages and downloads. Folio is unchanged

## 0.9.3

- **Nexus: Remember my username and password** (tickbox in the Account box, off by default). When ticked, the login is saved in `credentials.json` in the config folder (plain text, mode 600) and used to log in again by itself after a restart and when the site ends the session. Log out or **Forget saved password** deletes it. A wrong saved password is tried once and not again for 10 minutes. Without the tick nothing changes: the password is not stored
- **Nexus: starts by itself after a restart.** If it was running when the container stopped (backup, update), it starts again after 2 minutes. Setting on the Nexus page ("After a restart") or `NEXUS_AUTO_START_MINUTES` (0 = off). It stays stopped if you pressed Stop or Log out before, and it needs a remembered login or a valid session. Cancel on the page, Start, or Stop override the countdown
- New template field `NEXUS_AUTO_START_MINUTES` (advanced). Folio is unchanged. Roll back to `0.9.2` if needed; `credentials.json` stays in the config folder until you Forget it

## 0.9.2

- **Nexus now waits out a lost connection instead of retrying every few seconds.** When the internet (or the site) cannot be reached at all, it waits 1 minute after the first failed try, then 1 minute longer after each further try (1, 2, 3, 4 ... minutes). It never gives up and it does not skip the book or search page; it carries on from the same place when the connection returns, and logs `Connection is back`
- **Pause then Resume cuts a wait short**: it tries again at once, and the waits start again from 1 minute. Stop cancels the wait
- This covers search pages, book pages and downloads. It applies only when nothing can be reached (no internet, DNS not answering, host unreachable, connection refused). A site that answers with an error, a reset connection or a stalled download is handled as before
- The wait has no upper limit, as asked, so a long outage ends in long waits; use Pause then Resume once the connection is back to start again from 1 minute
- Folio is unchanged in this version

## 0.9.1

- Test build ahead of 1.0.0. The code is the same as 0.4.4 (Nexus and Folio apps, browser scripts, key field, manual adds overriding the blacklist); only the version number changes. If something breaks, roll back to `0.4.4`
- Browser scripts are unchanged: Folio 1.4.0, Nexus 1.4.3

## 0.4.4

- `userscripts/nexus-hentainexus.user.js` (now 1.4.3): the button on hentainexus.com was still too far right, and in 0.4.3 it also dropped onto the picture. The card crops its picture, so the button now takes its right edge from what the card actually shows, and sits in the card's title bar again. The page layout is untouched. Update the script in Tampermonkey; the container is unchanged apart from the version number

## 0.4.3

- `userscripts/nexus-hentainexus.user.js` (now 1.4.2): the Add / In library button sat about 20px past the right edge of each card on hentainexus.com, because the link around a card is wider than the card you see. The button is now placed from the card picture's own top-right corner and follows it when the window changes size. The page layout is still untouched. Update the script in Tampermonkey; the container is unchanged apart from the version number

## 0.4.2

- A book you add yourself (the Add button in the browser scripts, or pasting it on the Folio or Nexus page) is no longer stopped by an entry in the blacklist (`dontdownloadme.txt`). The log says `was on the blacklist; a manual add overrides that`, and the id is removed from the file. Automatic searches still honour the blacklist
- The tag safety check is **not** bypassed by a manual add. A book carrying a blocked tag is still refused and blacklisted again, whoever asked for it

## 0.4.1

- Fix in `userscripts/nexus-hentainexus.user.js` (now 1.4.1): the script resized some thumbnails on hentainexus.com so they overlapped. It no longer changes any layout; it only places the Add button over each card. Update the script in Tampermonkey; the container itself is unchanged apart from the version number

## 0.4.0

- **Browser add-on for both apps.** New `userscripts/` folder with two Tampermonkey scripts: `folio-nhentai.user.js` (nhentai.net) and `nexus-hentainexus.user.js` (hentainexus.com). Each shows "In library" on books you already have and an **Add** button on the ones you don't
- **New field in the Unraid template: `LIBRARY_IMPORT_KEY`.** It is the key the scripts send (as `X-Api-Key`). One variable covers both apps. Leave it blank and the add-on API stays switched off (requests get 401)
- Nexus gained the "is it in the library" check the Folio side already had: `POST /nexus/api/library/hentainexus/exists` with `{"ids":["123","456"]}`
- Through the combined container the paths carry the app prefix: `/folio/api/import/nhentai`, `/folio/api/library/nhentai/exists`, `/nexus/api/import`, `/nexus/api/library/hentainexus/exists`. Scripts from the separate Folio container need those prefixes and the new address and port
- The Nexus script could not be tried against the live site. If its buttons do not show on a page, tell me which page and I will adjust it

## 0.3.0

- **Nexus file names change.** The `HN` marker moves from the start to the end: `HN21950 Evening Light 2.cbz` becomes `21950 Evening Light 2 [HN].cbz`. The name now starts with the book number and title like Folio's, which suits LANraragi and other viewers
- Folio ignores files ending in `[HN]`, and Nexus only counts files that carry the tag, so a Nexus book and a Folio book with the same number never get mixed up (verified: both #101 downloaded side by side)
- On first start, books saved by older versions (`HN21950 Title.cbz`) are renamed to the new style, in the same folder, and never over an existing file. The log says how many. Set `RENAME_OLD_FILES=0` to skip this
- The setting is now `FILE_TAG` (default `HN`); it replaces `FILE_PREFIX`. Set it as a shared variable, not with a `FOLIO_` or `NEXUS_` prefix, so both apps agree
- Note for LANraragi: renamed files keep their content, so it should keep their entries, but a rescan may be needed

## 0.2.2

- Fix for Nexus downloads failing with `fetch failed: UND_ERR_HEADERS_OVERFLOW`. The site's reply carried more header data than Node's 16 KB default allows, so that book failed every time. Both apps now accept much larger headers (256 KB)

## 0.2.1

- Nexus reads a book's title from the page in more ways (a heading with any class, the page's title tag, or a plain heading) instead of only one exact form. A page where none work is now logged as a warning (`could not find the title on the page`) rather than quietly naming the file by number only, which is what LANraragi then shows
- A book with no title is named `HN123.cbz`, not `HN123 123.cbz`
- Books already saved with number-only names are not renamed

## 0.2.0

- Nexus: new **Pause / Resume** button. Pause lets the book that is downloading finish, then holds (between books and between search pages) until you press Resume. The clock freezes and picks up where it was. Stop still ends the run
- **Search page is remembered, in both Folio and Nexus.** The page the search is on is saved after every page, so a restart or a crash no longer sends you back to page 1. The next run starts two pages before where it stopped (new books push the pages down, so this avoids skipping any). It is cleared when the search finishes or when you change the search chips
- **Start the next search at page …** box in both Folio and Nexus: type a page and press Set, and the next run starts there once. 0 clears it
- Nexus still needs Start pressed after a restart; it then picks up from the saved page
- Folio: Pause already finished the current gallery; pressing Run now afterwards now carries on from the saved page

## 0.1.5

- Nexus now works like Folio: a cycle reads every page up to the page limit (all pages when the limit is 0) and downloads every new book it finds. Before, it stopped after 10 new books (`MAX_PER_CYCLE`) or after 40 already-in-library galleries in a row (`CATCH_UP_STREAK`)
- Both limits are now off by default. Set `NEXUS_MAX_PER_CYCLE` or `NEXUS_CATCH_UP_STREAK` to a number to bring either back; an explicit 0 now means off (before, 0 was ignored and the old default came back)

## 0.1.4

- Folio: a dropped or timed-out connection while searching is now retried (up to 4 times, waiting longer each time) instead of ending the cycle with a bare "fetch failed". The log now says the real reason, such as ETIMEDOUT or ECONNRESET
- Unraid template: added the Folio settings that the separate Folio container had and this one did not (`FOLIO_API_KEY`, `FOLIO_USER_AGENT`, `FOLIO_INCREMENTAL_PAGES`, `FOLIO_SAFETY_FILTER`, `FOLIO_FILENAME_TITLE_TYPE`, `FOLIO_DOWNLOAD_WORKERS`, `FOLIO_CIRCUMVENT_LOAD_BALANCER`)

## 0.1.3

- Both tabs show the log newest line first, so the latest activity is at the top of the log box and you no longer scroll down after switching tabs. If you scroll down to read something, new lines do not push it out of view

## 0.1.2

- Folio no longer stops a search early. Before, it ended the cycle after 50 already-in-library galleries in a row, even when the page limit was larger (a 10-page limit could stop on page 3). Now it reads every page up to the limit, and all pages when the limit is 0
- To get the old early stop back, set `FOLIO_CATCH_UP_STREAK` to a number such as 50

## 0.1.1

- Nexus: when it has to wait before retrying after an error (the site going quiet and throttling, a dropped or reset connection, or a "too busy" answer), the big clock now says "Trying again in …" and counts down, and the Now card says why it is waiting and how much of the book is already saved
- Waiting between downloads still shows "Next download in …" as before

## 0.1.0

First version. Folio and Nexus run side by side in one container, behind one page.

- Tabs for Folio and Nexus; each is its own dashboard with its own tags, login, settings and log
- One shared library folder. The top of the page shows the total and how many books came from Folio and from Nexus (plus any from other tools), with a Rescan button
- Per-app settings: set `FOLIO_<NAME>` or `NEXUS_<NAME>` to give one app its own value; plain `<NAME>` is shared
- Each app keeps its data in its own folder: `/app/config/folio`, `/app/config/nexus`, `/app/log/folio`, `/app/log/nexus`
- If one app stops it restarts on its own after 5 seconds without touching the other
- Included code: Folio 2.5.2 and Nexus 1.5.4, unchanged except that the log folder is configurable
