# Forecast models

An event's forecast comes from a **chain** of weather models, chosen per
instance (admin: *Area and models*) and optionally per event. For each hour
the first model in the chain that covers the place wins. Every page names the
models it used and each one's run.

```json
"sources": {
  "forecast": [{"model": "icon_d2", "until_h": 45}, {"model": "icon_eu", "until_h": 114}, "ecmwf_ifs"],
  "fill": ["ecmwf_ifs"],
  "probability": ["icon_d2_eps", "icon_eu_eps", "ecmwf_ens"]
}
```

`fill` supplies variables a model lacks. `probability` names ensembles for
the chance of rain: the share of members with at least 0.1 mm in the hour.
Without `sources` the forecast is MOSMIX alone.

| Id | Model | Reach |
|---|---|---|
| `mosmix` | DWD MOSMIX-L, statistical station forecast | ~5,600 stations worldwide, 10 days |
| `icon_d2`, `icon_d2_eps` | DWD ICON-D2, 2.2 km, ensemble of 20 | Germany and neighbours, 48 h |
| `icon_eu`, `icon_eu_eps` | DWD ICON-EU, 6.5 km, ensemble of 40 | Europe, 5 days |
| `icon_global` | DWD ICON, 13 km | global, 7.5 days |
| `ecmwf_ifs`, `ecmwf_ens` | ECMWF IFS HRES 9 km, ensemble of 51 | global, 15 days |
| `ecmwf_aifs`, `ecmwf_aifs_ens` | ECMWF AIFS (machine learning) | global, 15 days |
| `gfs`, `gefs` | NOAA GFS and its ensemble | global, 16 and 10 days |
| `arpege_europe`, `arpege_world` | Météo-France ARPEGE | Europe / global, ~4 days |
| `arome_france`, `arome_france_hd` | Météo-France AROME | France, ~2 days |
| `ukmo_global`, `ukmo_ukv` | Met Office Global 10 km, UKV 2 km | global 7 days / UK ~2 days |
| `mogreps_g`, `mogreps_uk` | Met Office ensembles | global 10 days / UK 5 days |

Domains, horizons and credits are in
[`app/providers/models.toml`](https://github.com/laffiesphere/Weatherfur/blob/main/app/providers/models.toml);
the reasoning in
[docs/ARCHITECTURE.md](https://github.com/laffiesphere/Weatherfur/blob/main/docs/ARCHITECTURE.md).

## Open-Meteo

By default the models come through [Open-Meteo](https://open-meteo.com)
(CC BY 4.0): one model at a time, the nearest grid cell, without elevation
downscaling, a few kB per answer. Each run is confirmed from its metadata.
Where Open-Meteo interpolates between 3- or 6-hourly steps, those hours are
used only if no model in the chain has real output for them. The admin's
Health tab shows the requests against the free tier's limits. A self-hosted
Open-Meteo or a paid key goes in `providers.openmeteo`.

## Native DWD models (optional)

If you have the bandwidth, the ICON models can be read from DWD itself
(`opendata.dwd.de/weather/nwp/v1`) by a background worker that fetches only
what open events need, within a daily budget. DWD publishes whole fields
only, so this downloads hundreds of MB per run:

| Per run | Download |
|---|---|
| ICON-D2 (to 48 h) | ~350 MB |
| ICON-EU (to 78 h) | ~780 MB |
| ICON-D2-EPS, 20 members | ~620 MB |
| ICON-EU-EPS, 40 members | ~850 MB |

```json
"providers": {"dwd_icon": {"enabled": true, "every_h": 6, "every_h_by_model": {"icon_d2": 3}, "max_mb_per_day": 6000}}
```

`python -m app.cli fetch --dry-run` says what would be fetched and what it
costs. Until a run is in, the same model comes through Open-Meteo.

## Other data

| Source | What |
|---|---|
| DWD POI reports, NOAA METAR | "Right now" |
| DWD WarnWetter | Official warnings in Germany |
| DWD radar, EUMETNET OPERA (MeteoGate), NOAA MRMS | Rain radar |
| DWD ICON-ART | Pollen (in season) |
| ERA5 (Copernicus), ECMWF EC46 and SEAS5 | The crystal ball |
| ERA5, CMIP6 HighResMIP, World Bank CCKP | The climate page |
| basemap.de, OpenFreeMap, Natural Earth | Maps |

Every source and its licence is listed on each instance at `/attributions`.
