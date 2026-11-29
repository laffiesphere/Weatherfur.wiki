# Info kiosk

`/e/<event>/display` (or `/display?event=<event>`) is a self-refreshing,
full-screen board for a screen at the info desk, ConOps or the lobby. Open
it in a browser, press F11, and leave it.

![The info kiosk](https://raw.githubusercontent.com/laffiesphere/Weatherfur/main/docs/screenshots/kiosk.webp)

- Built for a screen **standing on its end (portrait)**: the clock, the index
  with the mascot, the conditions and any warnings, the next 24 hours and the
  event's days, top to bottom. On a screen lying on its side the tiles fall
  into two columns. It fills the screen exactly and never scrolls.
- A **QR code** to the event's page, with a phone and an arrow pointing at it.
- The index **takes turns between full suit, partial and no suit**, ten
  seconds each, on a small rotating ring. `?suit=` holds it on one profile.
- Warnings are marked on the hourly bars. An event of a single evening gets
  one card for its own hours.
- The data sources are credited in the footer.

By default nothing on it reacts to clicks: most boards are a screen on a wall.
On a real touchscreen add `?touch`: tapping a bar shows that hour's
conditions, tapping a suit holds it, and both go back to live after 90
seconds.

An instance's admin can set the kiosk's units per event.
