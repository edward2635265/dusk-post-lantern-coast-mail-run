# Build transcript — Dusk Post (flight game)

Honest summary of the build session, 2026-12-19 (Asia/Taipei), prepared
locally for the make.fun "best flight game" bounty. Nothing was submitted,
no repository was created, and no account was logged into during this
session; the account owner confirmed submission on 2026-12-19; the package awaits the bounty opening (20:00 Taipei) before a repository is created.

## What was asked

A complete original flight game that plays offline in a desktop browser
from static files: keyboard + mouse, chase view over recognisable
terrain, aircraft in frame with instruments lit, a runway or target ring
ahead, and altitude / speed / heading on the HUD. Because judging
compares screenshots and a source outline, the visuals had to carry:
rich terrain (coast, islands, mountains, fields), dramatic sunset sky,
a detailed aircraft, glowing instruments, target rings, and a runway.

## What was built

**Dusk Post — Lantern Coast Mail Run.** A mail plane delivers eight
letters by threading glowing lantern rings over an island coast at
sunset, then lands back on the home runway before dark (5-minute dusk
timer + fuel). One self-contained `game/index.html` (~55 KB): inline
CSS/JS, canvas rendering, zero network requests, zero external assets.

- Pseudo-3D chase camera over a projected terrain mesh: 11 islands with
  sand coasts, patchwork fields, pine forest, rock and snowcaps, sea
  with sun glitter, villages with lit windows, a lighthouse with a
  sweeping beam, hangar and tower by the runway.
- Hand-drawn vector mail plane (envelope roundels, mail sacks, pilot
  with scarf, propeller blur, wingtip lanterns, gear) that banks,
  bobs, and drops lower in frame on final approach so the runway
  stays visible.
- Full loop: title → runway takeoff → eight rings (+1000 each) →
  graded landing → win screen; stall, ditching, terrain impact,
  nightfall and fuel exhaustion end the run. Pause and restart included.
- HUD: altitude (MSL/AGL), airspeed, vertical speed, compass tape,
  score, rings, dusk timer, fuel; lit brass gauges (airspeed, altitude,
  artificial horizon, heading, fuel), draggable throttle lever, radar.
- Controls: arrows/WASD, E/Q or Shift/Ctrl throttle, Space brake,
  mouse steering, wheel throttle, P pause, R restart, M mute.
- WebAudio oscillator sound (engine hum, delivery chime), silent until
  first interaction.
- Deterministic screenshot scenes: `#title`, `#flight`, `#rings`,
  `#landing` (plus `#win`/`#loss`).

## Process notes

- Mirrored the previous card-game package layout: `main.ts` (kit dossier
  logic plus game-file validation and a headless flight-model
  simulation), `vendor/makefun-game.ts` copied unchanged, README,
  MIT LICENSE, `screenshots/`.
- First renders exposed two real bugs, both fixed and re-verified with
  fresh screenshots: terrain polygons exploding near the camera (fixed
  with near-plane polygon clipping) and scenery drawn ~30× too large
  (a stray scale factor). A third investigation (instrumenting the page
  in headless Chromium) showed the runway was being drawn correctly but
  hidden behind the aircraft on final approach; the plane now sits lower
  in frame at low altitude and the landing scene is offset so the strip,
  markings, and hangar are clearly visible.
- Screenshots are real headless-Chromium renders of the hash scenes,
  converted to JPEG (each under the 256 KiB cap). Cover is `1-flight.jpg`.
- Verified: `node main.ts` exits 0 (validation + simulation + dossier),
  and `game/index.html` contains no external URLs.

## Still needed before submission

1. ~~User confirmation to submit.~~ Confirmed by the account owner on
   2026-12-19 (Taipei).
2. A public repository created **after** the bounty opens
   (2026-12-19 20:00 Taipei) containing this package.
3. The user's Solana wallet signing step on make.fun (never handled here;
   no wallet was created and no funds were touched).
