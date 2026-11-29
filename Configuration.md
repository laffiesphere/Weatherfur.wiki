# Configuration

`data/config.json` holds everything that is not an event. Most of it is also
set from the admin. After editing by hand, run `python -m app.cli check`
(it says what is wrong) and `docker compose restart`. The full schema, with
every key and its default, comes from `python -m app.cli schema`.

The `location` and `dwd` sections are the **venue**: the place the info kiosk,
the widget and `/api/v1` describe when no event is given.

| Section | What it sets |
|---|---|
| `site` | `name`, `public_url`, `tip_url` (a plain link for tips), `home_event` (where the old `/radar` and `/maps` lead) |
| `event`, `location`, `dwd` | The venue: name, coordinates, timezone, DWD station and warning areas |
| `events` | The events file, `access_days` (14: when a forecast opens), caching |
| `sources` | The default chain of forecast models for events without their own (see [[Forecast models|Forecast-Models]]). Empty: MOSMIX alone |
| `providers` | `openmeteo` (a self-hosted or paid Open-Meteo: URLs and `api_key`), `dwd_icon` (native DWD downloads, off by default) |
| `fsi` | The index's weights, thresholds and the suit knobs `fsi.suit` (see [[The Fursuiting Index|The-Fursuiting-Index]]) |
| `radar` | Which radars are offered (`dwd`, `opera`, `mrms`) and an optional MeteoGate key for OPERA |
| `map` | The detailed basemap. Default: basemap.de in Germany, OpenFreeMap elsewhere; Natural Earth borders underneath everywhere |
| `mascot` | One picture per band of the index plus `danger`; files in `static/mascot/` |
| `pollen` | Pollen on or off and its thresholds |
| `measurements` | How long own readings count as fresh and are kept (see [[Own measurements|Own-Measurements]]) |
| `observing` | Where "Right now" comes from outside DWD (NOAA METAR, `max_km`) |
| `longrange` | The crystal ball: base years, window, regimes |
| `climate` | The climate page: then and future periods |
| `admin` | `lan_only` (on: the admin only answers on the home network) |
| `hub` | This instance as a hub (see [[Hub and federation|Hub-and-Federation]]) |
| `api` | `rate_limit_per_minute`, `public_api_enabled` |
| `capacity` | The "busy" notice when many people look at once |
| `network` | Bind address and port |

## The look

`static/theme.css` is the look: palette, fonts, backdrop and cards. The
layout files only read its tokens, so re-branding means editing that one
file. Fonts are self-hosted, never loaded from Google. The index colours come
from the server (`app/fsi.py`), so the page, the kiosk and the API agree.
