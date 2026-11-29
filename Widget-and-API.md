# Widget and API

## The widget

`/embed` is a weather box made to sit in an `<iframe>` on someone else's page:
a con's site, a meet-up page, a group's site. **The builder at `/widget` writes
the code for you**, with a live preview: pick your event (or a place and a
time), a look, and copy the snippet.

![The widget builder](https://raw.githubusercontent.com/laffiesphere/Weatherfur/main/docs/screenshots/widget.webp)

Everything is set in the widget's address:

| Parameter | Does |
|---|---|
| `event` | One event's place and hours |
| `lat`, `lon` | A place instead; the nearest forecast is used and named |
| `start`, `end` | A time range, ISO 8601 (a bare date is the whole day; no offset means local time). Without one: the next 24 hours. Months ahead, a place in Europe gets the crystal ball |
| `margin` | Hours either side of the range for travel (default 4) |
| `title`, `lang`, `theme` (`dark`/`light`/`auto`), `layout`, `units`, `clock` | Heading, language and look |
| `accent`, `bg` | Your brand colour and the card colour, as hex. Kept readable automatically |
| `size`, `density`, `radius`, `border`, `pattern`, `font`, `mascot`, `hide` | Fine-tuning; the builder's looks (Standard, Clean, Compact, Big and round, Badge) set these for you |

The widget reports its height to the host page with `postMessage`, so a few
lines there can size the frame. It refreshes itself every ten minutes.

## The Weather API

Free JSON at `/api/v1`, no key needed. Documentation with a live "try it"
reference is on every instance at `/api-docs` and `/docs`.

| Endpoint | Gives |
|---|---|
| `GET /api/v1/fsi` | The index now |
| `GET /api/v1/current` | Current conditions |
| `GET /api/v1/forecast` | The hourly forecast with the index |
| `GET /api/v1/daily` | Day by day |
| `GET /api/v1/warnings` | Warnings in force |
| `GET /api/v1/scale` | The index's bands and colours |
| `GET /api/v1/overview` | All in one |
| `GET /api/v1/point` | Any place and time range (`lat`, `lon`, `start`, `end`) |
| `GET /api/v1/manifest` | The instance's public event list (see [[Hub and federation|Hub-and-Federation]]) |
| `GET /api/v1/measurements/latest` | The venue's own sensors (see [[Own measurements|Own-Measurements]]) |

Common parameters:

- `?event=<event>`: about that event instead of the instance's venue
- `?suit=`: a preset (`fullsuit`, `fullpartial`, `partial`, `none`) or parts such as `head,tail`;
  without it, a full suit. The answer says what it scored in `meta.suit`.

Every answer says which models and runs it came from. Please keep to the rate
limit (100 requests a minute by default) and credit the data sources named in
the answer.
