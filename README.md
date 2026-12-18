# Open Source M3U — Hindi / English / Marathi / Punjabi / Urdu + Indian languages

`final_m3u.m3u` is a single IPTV playlist that merges publicly available,
open-source live-TV streams for **Hindi, English, Marathi, Punjabi and
Urdu**, plus Bhojpuri, Gujarati, Bengali, Tamil, Telugu, Malayalam,
Kannada, Odia and Assamese, grouped into per-language categories so it's easy to browse in any
IPTV player (VLC, TiviMate, IPTV Smarters, etc.):

Each language is split into:

```
Movies · News · Entertainment · Music · Kids · Devotional · Sports · Education · Documentary · Business · Others
```

e.g. `Hindi Music`, `Hindi Kids`, `Hindi Devotional`, `Hindi Sports`,
`English Sports`, `English News`, etc. A channel's category comes from its
source group-title (movie/news/sport/music/kids/religious/entertainment/
education/documentary/business keywords, checked in that priority order for
channels tagged with more than one category). Whatever doesn't match any of
these keywords (general, culture, lifestyle, legislative, classic, travel,
weather, etc.) lands in the language's `Others` group.

## Source data

Channel metadata and stream links are sourced from the
[iptv-org/iptv](https://github.com/iptv-org/iptv) and
[iptv-org/database](https://github.com/iptv-org/database) open-source
projects — the largest community-maintained collection of public IPTV
streams, plus [Free-TV/IPTV](https://github.com/Free-TV/IPTV).
`scripts/build_sources.py` rebuilds `scripts/source_channels.json` from
the latest versions on every run: iptv-org's per-language playlists
(`hin`, `eng`, `mar`, `pan`, `urd`, `bho`, `guj`, `ben`, `tam`, `tel`,
`mal`, `kan`, `ori`/`ory`, `asm` — all English channels, not just
Indian), iptv-org's India and Pakistan country feeds, and Free-TV's India,
UK and USA playlists, de-duplicated by URL. Streams marked geo-blocked
outside India are skipped since they wouldn't play for Indian viewers.
Older India/Tamil list snapshots kept by the
[Vistaar](https://github.com/fortysev-en/vistaar) project are also read,
since they still carry streams iptv-org has dropped.
YouTube `/live` links are skipped (most IPTV players can't play them).
Streams that need a specific user-agent or referrer are checked with those
headers, and the playlist keeps their `#EXTVLCOPT` lines so players send
them too.

**Haryanvi** was requested but is not included: there is no genuine
Haryanvi-language broadcast channel in the open-source database (Haryana
state news channels broadcast in Hindi). If you know of a real Haryanvi
stream, add it to `scripts/source_channels.json` and it will be picked up.

Every run also pulls in any extra Hindi/English/Marathi/Punjabi/Urdu
channels available from the full India feed (`streams/in.m3u`) that
weren't already covered by the per-language playlists — e.g. Goldmines,
Bollygold, NH BollyFlix/BollyGold, Zee Cinemalu, News State, DD Sports.
`Star Movies` itself isn't included: it has no free/public stream in the
open-source database (it's a paid Disney-owned channel).

`scripts/add_public_domain_movies.py` additionally adds a curated,
genuinely public-domain **Movies** collection sourced from
[archive.org](https://archive.org) (classics like *Nosferatu*, *The
General*, *Night of the Living Dead*, *Plan 9 from Outer Space*) as an
on-demand `Public Domain Movies` group — real open-source movies, not
just live TV.

## Only working links

Free IPTV stream links go down/change constantly, so "working" is checked
automatically rather than by a one-time manual pass:

- `scripts/check_and_filter.py` requests every stream URL and keeps only
  the ones that respond successfully, then writes `final_m3u.m3u`.
- `.github/workflows/update-playlist.yml` runs this script daily (and on
  demand via **Actions → Update playlist → Run workflow**) and commits the
  refreshed `final_m3u.m3u` straight to this branch, so the file always
  reflects streams that were live at the last check.

To run the check yourself:

```bash
pip install requests
python3 scripts/check_and_filter.py
```

## EPG (program guide)

`epg.xml` is an XMLTV program guide covering as many of the playlist's
channels as have a real, no-login public EPG source (mostly via
`tataplay.com`, `airtelxstream.in` and `dishtv.in`, resolved automatically
from [iptv-org/api](https://github.com/iptv-org/api)'s `guides.json`
channel↔source mapping). `final_m3u.m3u`'s `#EXTM3U` line points at it via
`url-tvg`/`x-tvg-url`, so any player that reads those attributes (VLC,
TiviMate, IPTV Smarters, etc.) loads the guide automatically — nothing to
configure by hand. Channels with no matching source (smaller/local
channels) simply won't show program data, same as before.

Regenerated daily by the same workflow, in order:

1. `scripts/check_and_filter.py` → `final_m3u.m3u` (working links)
2. `scripts/build_epg_channels.py` → `scripts/epg_channels.xml` (maps each
   `tvg-id` still in the playlist to a site + site-specific channel id)
3. the [iptv-org/epg](https://github.com/iptv-org/epg) grabber, run against
   that channel list → `epg.xml`
4. `scripts/add_epg_header.py` stamps the `url-tvg`/`x-tvg-url` attributes
   onto `final_m3u.m3u`

To run it yourself:

```bash
pip install requests
python3 scripts/check_and_filter.py
python3 scripts/build_epg_channels.py
git clone --depth 1 https://github.com/iptv-org/epg.git epg-tool
cd epg-tool && npm install
npm run grab --- --channels=../scripts/epg_channels.xml --output=../epg.xml --maxConnections=10
cd .. && python3 scripts/add_epg_header.py
```

## Usage

Point any IPTV player at the raw URL of `final_m3u.m3u` in this repo, or
download it and open it directly in VLC (`Media → Open Network Stream`).
