# Dusk Post — Lantern Coast Mail Run

A complete, original, fully offline flight game for the desktop browser.
You pilot the last mail plane of the **Lantern Coast** at sunset: take off
from Home Island, thread **eight glowing lantern rings** over islands,
mountains, patchwork fields and harbour villages to deliver the evening
letters, then bring her home to the runway **before dark** — the dusk
timer and your fuel are both running down.

No build step, no network requests, no external assets, fonts, or
libraries — the whole game (terrain, aircraft, instruments, sound) is one
self-contained HTML file with inline CSS and JavaScript, rendered on a
canvas. All names, places, and artwork were created for this game.

## How to play

Open `game/index.html` in any desktop browser (double-click works), then
click **"Start the mail run"** or press Enter.

1. **Take off** — throttle up, roll down the Home Island runway, and pull
   up once you pass flying speed.
2. **Deliver the letters** — follow the gold guidance arrow and the ring's
   beacon of light. Flying through a lantern ring scores **+1000** and
   delivers that town's letter. The next ring is gold; later rings glow
   teal on the horizon and on your radar.
3. **Come home** — after the eighth letter, return to the runway, ease
   her down gently (slow, wings level, shallow descent), and roll to a
   stop. A silk-smooth touchdown earns a landing bonus, plus points for
   dusk and fuel remaining.
4. **Mind the clock** — you have five minutes of dusk and a tank of fuel.
   Nightfall, an empty tank, the sea, and the hills all end the run.

### Controls

- **Steer:** `A`/`D` or `←`/`→` bank and turn; `W`/`S` or `↑`/`↓`
  climb and dive. The **mouse steers too** — offset from screen centre
  banks and pitches the plane.
- **Throttle:** `E`/`Q`, `Shift`/`Ctrl`, the mouse **wheel**, or drag the
  brass throttle lever on the dashboard. `Space` is the air brake.
- **Pause** `P` or `Esc` · **Restart** `R` · **Mute** `M`.

### Instruments

The HUD shows altitude (MSL and AGL), airspeed, vertical speed, a
heading compass tape, score, rings delivered, dusk remaining, and fuel.
Along the walnut dashboard, lit brass gauges repeat airspeed, altitude,
artificial horizon, heading, and fuel, beside the throttle quadrant.
A radar chart (top right) plots the islands, the runway, and every ring.

Sound is synthesized with WebAudio oscillators — engine hum that follows
the throttle, a chime arpeggio for each delivery — and stays silent until
your first click or keypress.

## Screenshots

The game ships with built-in scene shortcuts for capturing screenshots —
append a hash to the URL and it loads straight into that populated,
deterministic frame (any key or click unfreezes play):

- `game/index.html#flight` — banking toward a lantern ring over Ember Peak
- `game/index.html#rings` — threading a ring at sunset, letter delivered
- `game/index.html#landing` — final approach to the Home Island runway
- `game/index.html#title` — title screen over the coast
- (`#win` / `#loss` also exist for the end screens)

Captured screenshots live in `screenshots/` (the first by name is the cover).

## File layout

```
flight-game/
├── game/
│   └── index.html        # the complete playable game (offline, self-contained)
├── screenshots/          # flight / rings / landing / title captures
├── main.ts               # Node 22+ entry: validates the game, simulates the
│                         # flight model headlessly, writes the dossier
├── vendor/
│   └── makefun-game.ts   # vendored make.fun dossier library (unchanged)
├── README.md             # this file
└── LICENSE               # MIT
```

## Checking the package

With Node 22 or newer (no dependencies):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This verifies that `game/index.html` is self-contained with no external
references, runs a headless simulation of the flight model (takeoff roll,
climb, ring capture, landing flare), then copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`.
