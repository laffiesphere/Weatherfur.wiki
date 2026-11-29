# Running your own instance

An instance is one Docker container and one folder of data. It runs on any
machine with Docker and Docker Compose, x86 or ARM: a small rented server, a
box at home or a Raspberry Pi at the venue. 1 GB of memory is plenty.

## 1. Build the image

A ready-made image on GitHub's registry comes with the first release. Until
then, build it from the code, under the name the compose file expects:

```bash
git clone https://github.com/laffiesphere/Weatherfur.git
docker build -t ghcr.io/laffiesphere/weatherfur:latest Weatherfur
```

## 2. Make your instance's folder

```bash
mkdir weatherfur && cd weatherfur && mkdir data
cp ../Weatherfur/compose.example.yml compose.yml
docker compose run --rm weatherfur python -m app.cli init
```

`init` puts `config.json` and `events.json` into `data/`. The container
writes to `data/` as user 1000. If your user has another id, say so in a
`.env` file before the last line:

```bash
echo "UID=$(id -u)" > .env; echo "GID=$(id -g)" >> .env
```

Set `TZ` in `compose.yml` to your venue's time zone.

## 3. Start it

```bash
docker compose up -d
docker compose logs -f    # what it is doing; Ctrl+C leaves it running
```

The site is now at `http://<your server>:8000`.

## 4. Set it up in the admin

Open `http://<your server>:8000/admin` **from the same network**. The admin
never answers through a proxy, a tunnel or the internet. On a rented server,
reach it through SSH:

```bash
ssh -L 8000:127.0.0.1:8000 you@your-server    # then open http://localhost:8000/admin
```

Your first visit sets the admin password. Then:

- **Area and models**: your venue, the area your instance covers and its
  forecast models. *Suggest a start* picks sensible ones and shows how much
  data each choice downloads.
- **Events**: add your event with its dates, place, pictures and words.
  Delete the sample events.
- **Furcasters**: set the desk's password and give it to your furcasters.
- **Health**: later, to check that the models arrive and the free data
  limits hold.

More in [[Admin and furcasters|Admin-and-Furcasters]]. If you prefer files,
see [[Events file|Events-File]] and [[Configuration]];
`python -m app.cli check` says what is wrong with them.

## 5. Open it to your con

Put a reverse proxy with HTTPS in front of port 8000 (Caddy, nginx, Traefik)
or a tunnel such as Cloudflare Tunnel, and link your event page from your
website.

**The proxy must pass on the visitor's address** (`X-Forwarded-For`). Caddy,
Traefik and Cloudflare do so by themselves; nginx needs
`proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`. That header is
how the site tells the internet from your network: without it the admin
would answer the internet too.

## Keeping it running

**Back up `data/`.** Everything your instance keeps is there:
`admin.sqlite` (events, pictures, furcaster warnings, own stations),
`auth.json` (password hashes) and your files. `furweather.sqlite` is a cache
and may be lost.

**Update:** `git -C ../Weatherfur pull`, build the image again as in step 1,
then `docker compose up -d`. Once the image is published it is just
`docker compose pull && docker compose up -d`. The image never touches
`data/`.

## Without Docker

```bash
pip install -r requirements.txt
python -m app          # port 8000
```

Native DWD downloads (off by default) also need `libaec0`
(`apt install libaec0`).

## The name

Run your instance under the name Weatherfur; that is what it is for. A public
fork that runs a hub or a service of its own needs its own name, so visitors
know whose site they are on.
