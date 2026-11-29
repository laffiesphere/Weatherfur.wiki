# Hub and federation

Every Weatherfur instance can serve its own events. A **hub** is an instance
that also lists the events of other instances. weatherfur.org is the hub.

## Your instance on weatherfur.org

1. In your admin, *Area and models*, tick **Show us in the Weatherfur hub**.
   Your instance then publishes its upcoming events at `/api/v1/manifest`
   (never samples, never events it lists from others).
2. Tell us your instance's address through the
   [contact form](https://forms.gle/LMTQHvd5frtd7QJH6).
3. The hub's admin adds it. Nobody can list themselves.

The hub **only reads** your public manifest and never writes to your
instance; there is no token or login involved. A new event, or a new logo or
website, waits until the hub's admin approves it; dates, place and words
update by themselves. The hub's page for your event leads to your own
instance. Untick the box and your events leave the hub at its next read.

## Running a hub

Set `"hub": {"enabled": true}` in `config.json`. The *Hub* tab in the admin
lists the instances to read; each is read every `hub.refresh_minutes`.

Everything a hub reads is treated as hostile until checked: only public
addresses and HTTPS, no redirects, size and time limits, cleaned text,
https-only links, logos copied once and re-encoded as WebP. An instance that
is down keeps its last good list for `hub.stale_days`. The full threat table
is in
[docs/ARCHITECTURE.md](https://github.com/laffiesphere/Weatherfur/blob/main/docs/ARCHITECTURE.md#hub-and-federation-phase-3-built-2026-11-24).

A public fork that runs a hub of its own needs a name of its own.
