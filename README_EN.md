# maibot_plugin_Helldivers · Helldivers 2 Intel Assistant

English | [简体中文](README.md)

> A Helldivers 2 galactic-war image-intelligence plugin for MaiBot.

Provides the galactic-war Dashboard, real-time statistics, major/personal
orders, the war map, warfront rankings, global events, Steam announcements,
the Helldivers Wiki, the arsenal database (weapons · armor · enemies),
Companion webpage screenshots with translation, Bilibili "Galaxy News"
subscription push, and a data-source self-diagnostic. Includes two-layer
caching, rate-limited retries, glossary pre-substitution, and AI translation.

## Features

- **Galactic-war image cards**: Dashboard overview, detailed statistics,
  major order, war map, global events, faction warfront Top 10,
  and planet details.
- **Companion screenshots with translation**: native webpage screenshots
  (news / homepage / DSS / planet) plus Chinese translation, with background
  warm-up and automatic push of news updates to subscribed groups.
- **External info**: Steam update announcements, Helldivers Wiki lookup
  (with automatic Chinese translation), and the arsenal equipment/enemy database.
- **Bilibili Galaxy News**: watches a configured Bilibili uploader's posts and
  pushes keyword-matched ones to subscribed groups.
- **Data-source self-diagnostic**: `/hd2ping` reports data-source health,
  cache age, and key configuration at a glance.

## Commands

| Command | Description |
|---|---|
| `/dashboard` | Galactic-war overview (real-time data, image) |
| `/hd2stats` | Detailed galactic-war statistics (real-time data, image) |
| `/order` | Current major order card |
| `/map` | Galactic-war map (faction territory) |
| `/warfront <faction>` | Faction warfront Top 10 (factions: Terminids / Automaton / Illuminate) |
| `/global_events` (`events`) | Global events |
| `/steam` | Steam update announcements (image first, text fallback) |
| `/wiki <keyword> [-f]` | Wiki lookup; `-f` for the full text |
| `/hd2data <name>` | Arsenal lookup; supports nicknames (e.g., 电喷, 泰坦) |
| `/hd2ping` | Data-source health / cache-age self-diagnostic |
| `/hd2news` | Companion latest news (screenshot + translation) |
| `/hd2news订阅` (subscribe) / `/hd2news退订` (unsubscribe) | Toggle automatic news-update push for this group |
| `/companion` | Companion homepage screenshot |
| `/dss` | Democratic Space Station panel + Chinese intel |
| `/planet <name/number/link>` | Planet detail screenshot (supports Chinese names and links) |
| `/hd2refresh` | Force-refresh Companion screenshot cache |
| `/银河快报` (galaxy_news) | Fetch the latest Bilibili Galaxy News issue immediately |
| `/银河快报订阅` (galaxy_news_subscribe) / `/银河快报退订` (galaxy_news_unsubscribe) | Toggle Galaxy News push for this group |
| `/hd2`, `/hd2help` | Short help / full command list |

All commands accept both a `/` prefix and the bare command word (e.g. `总览`,
`银河快报`), case-insensitive.

## Installation

1. Copy this directory as a whole into MaiBot's `plugins/` directory.
2. Start MaiBot (or reload the plugin). The Python dependencies declared in
   `_manifest.json` (aiohttp, Pillow) are installed automatically by the
   dependency pipeline; you can also run `pip install -r requirements.txt`
   manually.
3. On first load the Runner generates and maintains `config.toml`
   automatically (86 default fields including the reserved section); every
   field is documented in Chinese in the MaiBot WebUI plugin-config form, and
   saving there takes effect immediately.

### Optional: Companion webpage screenshots (off by default)

> **⚠️ Important**: `/hd2news`, `/companion`, `/dss`, and `/planet` depend on
> the `enable_companion_screenshots` switch, which is **off by default** —
> besides the Python package they also require downloading a Chromium browser.
> Out of the box these four commands reply with explicit enable instructions,
> while all other commands (war status, stats, orders, map, wiki, arsenal, …)
> are unaffected.

To enable:

`/hd2news`, `/companion`, `/dss`, and `/planet` require Playwright + Chromium:

```bash
pip install "playwright>=1.50.0"
python -m playwright install --with-deps chromium
```

Then turn on `enable_companion_screenshots` in the plugin config and save
(applies automatically ~3s after saving in the WebUI, no reload needed).

Without it these commands degrade gracefully with a hint; other commands are
unaffected.

**System libraries**: Playwright's Chromium requires system libraries; when
they are missing, screenshots fail with `Host system is missing dependencies`
or simply time out. `--with-deps` installs them automatically via apt
(Debian/Ubuntu).

**Chinese fonts**: a CJK font must be installed (Debian/Ubuntu:
`apt-get install fonts-noto-cjk`). A missing font does **not** raise an error,
but Chinese text in the Pillow-rendered cards and in Companion screenshots
shows up as tofu boxes (□). The plugin looks up fonts in the order
`NotoSansCJK` → `wqy-zenhei` → `DejaVu`.

**If Chromium download is slow or blocked** (common on mainland-China servers):
download the matching `chrome-headless-shell-linux64.zip` on a machine with
normal internet access (the plugin launches headless, so the full Chrome build
is not needed), then unzip it into
`~/.cache/ms-playwright/chromium_headless_shell-<build>/` and `chmod +x`. The
build number appears in the `playwright install` error message.

## Configuration

`config.toml` is generated and maintained by the Runner (86 fields
including the Runner-reserved section); the MaiBot WebUI settings form
shows every field name and description in Chinese. After saving, the plugin
automatically rebuilds its components from the new config (with a ~3s
debounce), so no reload is needed. Key fields:

| Field | Description |
|---|---|
| `api_contact` | Recommended: a real email, to follow Helldivers community API etiquette |
| `war_id` | Current war ID (default 801; change on season rotation) |
| `proxy_url` | HTTP proxy (optional) |
| `enable_companion_screenshots` | Companion screenshot master switch (off by default; install Playwright first) |
| `companion_render_backend` | playwright (recommended) / local / browserless |
| `enable_bilibili_galaxy_news` | Bilibili Galaxy News push master switch (off by default) |
| `bilibili_cookie` | Bilibili cookie; must contain SESSDATA; do not commit to the repo |
| `enable_translation` | AI translation switch; see `translation_*` field descriptions in the WebUI form |

Full field list and descriptions: [`hd2/config_schema.py`](hd2/config_schema.py)
(consistent with the WebUI).

## Notes

- **API rate limits**: the community API returns 429; the plugin includes global
  rate limiting and bounded retries. Keep `cache_update_interval` at 120–300s.
- **Translation model**: for free models, disable streaming
  (`translation_stream=false`) and raise `translation_timeout`. Companion
  screenshot translation relies on background warm-up.
- **Companion screenshots**: require Playwright + Chromium. Images exceeding the
  IPC frame budget are automatically re-encoded to JPEG before sending.
- **Galaxy News**: background monitoring requires `bilibili_cookie` (with
  SESSDATA); a polling interval of ≥300s is recommended to reduce risk-control
  triggers. The first start only builds a dynamic baseline and does not backfill
  old posts.
- **Config hot-apply**: after saving in the WebUI, the plugin automatically
  rebuilds clients, monitors, and warm-up from the new config (~3s debounce);
  persisted subscriptions are unaffected. For a full reload, send
  `/pm plugin reload github.fiatlux2333.hd2-helper`.

## Data Sources

- [Helldivers 2 Community API](https://api.helldivers2.dev) — galactic-war data
- HD2Tool gear catalog (GitHub raw plus gh-proxy.org / cdn.jsdelivr.net mirrors) — weapon/stratagem/armor stats and Chinese names
- dionatha supplementary catalog (helldivers-api.dionatha.com.br, daily-synced wiki.gg data) — fallback for gear/bonds not yet in HD2Tool
- [Steam News API](https://store.steampowered.com/news/?appids=553850) — Steam update announcements
- [Helldivers Wiki](https://helldivers.wiki.gg) — wiki articles
- [Helldivers Companion](https://helldiverscompanion.com) — webpage screenshots
- Bilibili Galaxy News space — Galaxy News posts

> Trend speed, estimated completion time, and faction warfronts are
> plugin-computed estimates and do not represent official conclusions.

## References & Credits

- [astrbot_plugin_Helldivers](https://github.com/fiatlux2333/astrbot_plugin_Helldivers) — command-design and data-layer reference
- [xiaoyueyoqwq/hd2_qqbot](https://github.com/xiaoyueyoqwq/hd2_qqbot) — early implementation and command-design reference
- [Stonemercy/Galactic-Wide-Web](https://github.com/Stonemercy/Galactic-Wide-Web) — war-panel reference
- Helldivers Companion — data and visual reference
- [Helldivers 2 Community API](https://api.helldivers2.dev) — galactic-war data
- [MaiBot](https://github.com/Mai-with-u/MaiBot) / [maibot-plugin-sdk](https://github.com/Mai-with-u/maibot-plugin-sdk) — bot framework and plugin SDK

## Disclaimer

This is an unofficial community project with no affiliation or authorization
from Arrowhead Game Studios, Sony, or PlayStation. "HELLDIVERS" and other names
belong to their respective rights holders and are referenced only as necessary
for compatibility. Use of this plugin must comply with the terms of each data
source.

This project is licensed under the [MIT License](LICENSE).

For Super Earth, for managed democracy! 🌍
