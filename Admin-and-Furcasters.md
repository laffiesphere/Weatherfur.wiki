# Admin and furcasters

## The admin

`/admin` runs an instance from the browser. It answers **only on the home
network**: through a tunnel or proxy it is not there at all
(`admin.lan_only`). Your first visit from the home network sets its password.

| Tab | What it does |
|---|---|
| **Events** | Every event as a card (cover, logo, name, link, dates). The editor has a live preview and covers the name and link, dates, pictures (uploaded and turned into WebP), the place on a map (city, country and warning area filled in for you), weather stations, the front-page text, the kiosk's units and the forecast models. Every save keeps the version before it; any earlier version can be put back. |
| **Area and models** | The venue, the area the instance covers, its default chain of forecast models, how much data each choice downloads, and "Show us in the Weatherfur hub". |
| **Maps** | Which model maps are offered. |
| **Stations** | The instance's own weather stations (see [[Own measurements|Own-Measurements]]). |
| **Health** | Open-Meteo's free-tier limits against the requests sent (minute, hour, day, month, 30 days), each model's health, the database, the long-range outlook. |
| **Furcasters** | Their password, their warnings, and whether they may switch the lead model. |
| **Hub** | Only on a hub: the instances it lists (see [[Hub and federation|Hub-and-Federation]]). |

Unsaved changes show in a save bar with what they cost in data. What the admin
writes lives in `data/admin.sqlite`. After every save it also writes
`data/events.json` as a readable copy (the one before goes to
`data/backups/`). If you edit that copy by hand, the Events tab offers to take
it over.

## Furcasters

Furcasters are the con's weather volunteers. On the **furcaster desk**,
`/furcaster`, they post warnings from their phones wherever they are:

- a traffic light: **green** good to know or all clear, **yellow** take care,
  **red** act now
- what it is about (24 kinds, from thunderstorm and heat to Saharan dust)
- a headline, what to do, and from when until when

The desk has templates, recent warnings, and the weather now and in the next
three hours. A warning shows at once on the event page, its info kiosk, the
widget and the front page, with the furcaster's name, and never looks like an
official warning. Who becomes a furcaster is up to your con.

## Passwords

One password for the admin and one for the furcaster desk per instance, kept
only as scrypt hashes in `data/auth.json`. From the command line:

```bash
docker compose exec weatherfur python -m app.cli password admin
docker compose exec weatherfur python -m app.cli password furcaster
docker compose exec weatherfur python -m app.cli password furcaster --off
```

A new password logs out everyone who used the old one.

## "Right now" worldwide

An event's *Right now* is measured at its DWD station if that reports. If not
(most stations abroad), the nearest station that reported in the last two
hours stands in, within `observing.max_km` (40 km): another DWD station or an
airport's METAR through NOAA. The admin can choose the station instead, or
one of the instance's own. `observing.noaa: false` asks NOAA nothing.
