# FIREBREAK — Last Flight Before Dark

[![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/c/best-flight-game-20261220-1200)
[![entry](https://make.fun/badge/best-flight-game-20261220-1200/GeMseN-Test/firebreak-flight.svg)](https://make.fun/c/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/GeMseN-Test/firebreak-flight/rank.svg)](https://make.fun/c/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/GeMseN-Test/firebreak-flight/reward.svg)](https://make.fun/c/best-flight-game-20261220-1200)

An original 3D firefighting flight game that plays offline in a desktop
browser from its own files — no network, no libraries, one HTML file.

Blue hour over snowy pine mountains. Three wildfires are closing on a
lit village. You fly a yellow twin-engine water bomber: scoop 6,000
litres from the reflective lake, line up the cyan drop-point ring, and
choose a half drop (3,000 L) or a full drop. Wind feeds every fire, so
a fire you ignore grows back. Land on the lit mountain runway to
refuel and repair. Beat the dark.

## Play

Open `game/index.html` in desktop Chrome (or serve `game/` with any
static server). Press **FLY**.

| Key | Action |
| --- | --- |
| W / S | pitch |
| A / D | roll / turn |
| Shift | boost |
| Space | drop water |
| X | half / full drop |
| G | landing gear |
| C | chase / cockpit camera |
| P | pause |
| R | restart |
| M | mute |

Fly low over the lake through the cyan scoop gates to refill. The HUD
shows speed, altitude, heading compass, water tank, mission, score,
time to dark, a minimap, a target arrow and a live drop-point ring.
Cockpit view has lit gauges and an artificial horizon. Engine, drop
and alarm sounds are generated with WebAudio — no audio files.

## Screenshots

Real renders of the game's own code (`?scene=drop|scoop|return`):

- `screenshots/drop.jpg` — the half drop over Pine Ridge
- `screenshots/scoop.jpg` — cockpit scoop run over the lake
- `screenshots/return.jpg` — gear down for the runway at night

## Layout

- `game/index.html` — the whole game (canvas 3D, terrain heightfield,
  painter-sorted rendering, particles, HUD)
- `main.ts` — hand-in program (Node 22): copies game + screenshots to
  the output folder and writes the dossier
- `vendor/makefun-game.ts` — kit dossier builder, unchanged

MIT licensed. Original idea, art, names and sounds.
