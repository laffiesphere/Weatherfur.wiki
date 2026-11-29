# The Fursuiting Index

The index rates suiting conditions from **0 (stay out of suit) to 10
(perfect)**. With no suit at all it is called the *Outdoor Index*.

| Band | Score |
|---|---|
| Excellent | 8.5 and up |
| Good | 7 to 8.5 |
| Fair | 5 to 7 |
| Poor | 3 to 5 |
| Bad | under 3 |

## What goes in (full suit)

| Factor | Weight | Why it matters |
|---|---|---|
| Temperature | 50 % | **Wet-bulb temperature** plus a sun load. A suit blocks the sweat evaporation your body relies on, so this dominates. The bands sit on the heat-index steps: 18.5 °C effective wet-bulb is where *caution* begins, 24 °C *extreme caution*, 27 °C *danger*. |
| Rain | 30 % | Rain rate blended with probability, plus a penalty for ground still wet from the last 24 h. Steep at the bottom: a suit soaks rain up and stays wet. |
| Wind | 12 % | U-shaped: dead calm turns a suit into an oven, gales are dangerous. Best around 1 to 3 m/s. |
| Humidity | 8 % | Dew point. |

**Heat and rain are ceilings**, not just terms in the mean: the index is the
lowest of the weighted mean, the temperature score and the rain score. A dry
hour cannot lift a dangerously hot one into the middle of the scale, and a
downpour is more than a three-point problem. The chance of rain counts as its
square root in a full suit: being caught out in suit is far worse than a dry
hour is good.

*Why this score?* under the number shows the breakdown.

## Suit profiles

A profile is the set of parts someone wears: `head`, `body`, `handpaws`,
`feetpaws`, `tail`.

| Preset | Parts |
|---|---|
| Fullsuit | head, body, hand paws, feet paws, tail |
| Full partial | head, hand paws, feet paws, tail |
| Partial | head, hand paws, tail |
| No suit | none: an ordinary outdoor comfort score |

Every part carries a share of five **exposures**; a profile's exposure is the
sum over its parts (each column sums to 1):

| Part | heat | sun | rain | ground | gust |
|---|---|---|---|---|---|
| head | 0.35 | 0.30 | 0.30 | 0 | 0.70 |
| body | 0.45 | 0.55 | 0.30 | 0.15 | 0.20 |
| handpaws | 0.07 | 0.05 | 0.10 | 0 | 0 |
| feetpaws | 0.08 | 0.05 | 0.15 | 0.60 | 0 |
| tail | 0.05 | 0.05 | 0.15 | 0.25 | 0.10 |

Each sub-score sits between its full-suit value and an out-of-suit value, by
exposure:

- **Heat**: the effective wet-bulb moves down by `(1 − heat) × 3 K` (sweat
  can evaporate), and the sun load shrinks to 35 % on bare skin. Out of suit
  the **cold** starts to count, from the wind chill.
- **Rain**: the chance of rain is weighed as `p^(1 − 0.5 × rain)`: the square
  root in a full suit, the plain chance out of one. Wet ground costs
  `2 × ground`, so feet paws and tails, not heads. Thunderstorms cap everyone
  at 2.
- **Wind**: dead calm only hurts in proportion to heat exposure. Strong gusts
  (≥ 15 m/s) cap at 3 with a head on, up to 6 without. Severe gusts
  (≥ 20 m/s) cap everyone at 1.
- **Humidity**: the dew-point steps move up by `(1 − heat) × 2 K`.

The knobs are in `config.json` under `fsi.suit` (see [[Configuration]]).
They are a reasoned starting point, not a measurement. Reports from partial
suiters and people out of suit at a con are welcome in the
[issues](https://github.com/laffiesphere/Weatherfur/issues).

## The suit figure

The suit picker draws `static/suit/figure.svg`. To use your own drawing,
replace that file:

- every element with `data-part="head|body|handpaws|feetpaws|tail"` is one
  clickable region; a part made of several shapes is one `<g data-part="…">`
- worn parts get `is-on` and are filled with the accent colour; the file's own
  colours are overridden
- `class="line"` is detail drawn on top, never filled; `class="decor"` is
  ignored for clicks
- draw back to front (tail first), portrait, roughly 2:3

Scripts in the file are stripped.
