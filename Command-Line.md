# Command line

Inside the container: `docker compose exec weatherfur python -m app.cli <command>`
(or `docker compose run --rm weatherfur …` when it is not running). Outside
Docker: `python -m app.cli <command>`.

| Command | Does |
|---|---|
| `init` | Puts the starter `config.json` and `events.json` into the data directory |
| `check` | Reads both files the way the site does and says what is wrong: wrong types, unknown keys, broken events, typos in model chains, models that do not cover an event's place |
| `schema` | Prints the JSON Schema of `config.json` |
| `password admin` / `password furcaster` | Sets a password (`--off` switches the furcaster desk off) |
| `fetch` | Fetches the native DWD model runs open events need (`--dry-run` says what and how much) |
| `longrange` | Fetches what the crystal ball needs |
| `climate` | Fetches what the climate page needs |
