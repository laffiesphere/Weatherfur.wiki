# The events file

Most instances manage their events in the admin (see
[[Admin and furcasters|Admin-and-Furcasters]]). The same events can also be
written by hand in `data/events.json`, which is re-read whenever it changes.
Once the admin has saved, its database is the source and `events.json` a
readable copy; the Events tab offers to take a hand-edited copy over.

```json
{
  "slug": "ef31",
  "name": "Eurofurence 31",
  "short_name": "EF31",
  "tier": "convention",
  "kind": "convention",
  "start": "2027-08-18",
  "end": "2027-08-22",
  "tbc": true,
  "timezone": "Europe/Berlin",
  "attendance": 5000,
  "location": { "name": "CCH", "city": "Hamburg", "country": "DE", "latitude": 53.5613, "longitude": 9.9863 },
  "dwd": { "station_id": "10147", "station_name": "Hamburg-Fuhlsbüttel", "warncells": ["102000000"] },
  "website": "https://www.eurofurence.org",
  "partner": { "name": "Eurofurence", "blurb": "…", "logo": "/partners/eurofurence.webp" },
  "links": [{ "label": "Eurofurence Notifications", "url": "https://t.me/efnotifications" }],
  "travel_days": 1
}
```

| Key | Does |
|---|---|
| `slug` | The address, `/e/<slug>`: lower-case letters, digits, dashes |
| `tier` | `convention` (several days, listed first) or `event` (dances, furwalks, meets) |
| `kind` | `convention`, `dance`, `furwalk`, `meet`, `party` or `other` |
| `start`, `end` | A bare date is the whole day. A date-time without an offset is local time (`"2026-11-14T13:00"`). An event up to 24 h long counts as one evening. `"+2"` or `"+2T20:00"` counts days from today, for test entries |
| `tbc` | Dates not confirmed yet |
| `attendance` | Roughly how many people come; the biggest are featured on the front page |
| `dwd.station_id` | Leave out to use the nearest MOSMIX station within 60 km |
| `dwd.warncells` | DWD warning areas. Leave out outside Germany; the page then says there are none to show |
| `partner` | The organisation's name, its own words and its logo (`static/partners/`); `name` appears once in the "trusted by" strip |
| `links` | Extra links on the event page (http/https only) |
| `travel_days` | Arrival and departure days either side, scored but not counted in the event's own score. Default 1 for conventions, 0 otherwise |
| `measurements` | Your own venue sensors report from this event's venue |
| `sources` | This event's chain of forecast models (see [[Forecast models|Forecast-Models]]) |
| `sample` | Only shows how the site looks: marked *Sample*, never listed under "trusted by" |
| `preview` | For a sample (on unless `false`): until its forecast opens, shows today's weather at its venue as a stand-in |

Each day is scored over its daytime hours (07:00 to 23:00), or over the
event's own hours on a day it starts or ends part-way. An event leaves the
overview once it is over; its page stays up and says so.
