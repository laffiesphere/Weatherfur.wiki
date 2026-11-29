# Your own measurements

The official station is often a few kilometres out of town. A sensor at the
venue can post its own readings, and the site shows the newest one in
*Right now* (on the event page of an event with `"measurements": true`, and
on the info kiosk) while it is fresh (15 minutes by default).

## Sending readings

Either give each sensor a **station key** (admin, *Stations* tab; shown once,
writes only as that station), or set one instance-wide token in a `.env` file
next to the compose file (never in the repository):

```bash
EFW_MEASUREMENT_TOKEN=some-long-random-string
```

Then any device that can make an HTTPS request (an ESP32, a Raspberry Pi, a
phone shortcut) sends readings, for example once a minute:

```bash
curl -X POST https://<host>/api/v1/measurements \
     -H "Authorization: Bearer $EFW_MEASUREMENT_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"sensor_id": "cch-entrance", "label": "CCH main entrance", "temperature_c": 23.4, "humidity_percent": 55}'
```

Only `temperature_c` is required; `humidity_percent`, `pressure_hpa`,
`wind_speed_kmh` and `time` (ISO 8601 with an offset) are optional. Without a
token or key, posts are refused.

Readings are public to read: `GET /api/v1/measurements/latest` and
`GET /api/v1/measurements?sensor_id=…&hours=…`. They are kept in the
database, so a restart keeps the history.

The index is still scored from the forecast and the official station: it
needs wind and rain as well as temperature.
