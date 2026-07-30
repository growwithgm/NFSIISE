# NFS II: Special Edition — Full Design Teardown & Remake Spec

**Purpose:** Reference document for building an original arcade racer that captures the 1997 NFS II SE
feel. Column 3 of every table shows how to implement it legally in your own game.

> **Scope note:** This document is design research only. It describes *how the original game was
> designed*, and how to build something new in that spirit. It is **not** a description of this
> repository — NFSIISE is a wrapper that runs the original retail game, and nothing here changes it.
> See [§9 Legal Summary](#9-legal-summary).

---

## Table of contents

1. [Core facts](#1-core-facts)
2. [Game modes](#2-game-modes)
3. [Driving styles](#3-driving-styles)
4. [Tracks](#4-tracks)
5. [Cars](#5-cars)
6. [Complete cheat code list](#6-complete-cheat-code-list)
7. [Cheat system — implementation spec](#7-cheat-system--implementation-spec)
8. [Build priority](#8-build-priority)
9. [Legal summary](#9-legal-summary)

---

## 1. Core facts

| | |
|---|---|
| Original release | NFS II — PlayStation 31 Mar 1997, PC 30 Apr 1997 |
| SE release | PC only — 29 Oct 1997 (US), 2 Feb 1998 (EU/JP) |
| Developer | EA Canada |
| Renderer | Software + 3dfx Voodoo (Glide API) |
| Resolution | 640×480 VGA |
| Grid size | 8 racers (9 in Knockout, SE) |

**The design pivot that defined it:** For the sequel, EA dropped the Road & Track magazine license and
went to car manufacturers directly. That freed them to abandon simulation entirely — simpler driving
model, exotic fantasy locations, and big jumps. This is the single most important thing to copy:
*NFS II is not a racing sim wearing arcade clothes. It is an arcade game that happens to have cars.*

---

## 2. Game modes

| Mode | Rules | Notes for your build |
|---|---|---|
| **Single Race** | One-off race, any track, any car | Ship this first |
| **Tournament** | Race all courses; score points by finishing position. Higher position = more points. Bonus cars unlock at point thresholds | SE changed this from the original's "win every race" requirement — SE's points system is far more forgiving. Copy SE's version |
| **Knockout** | 2-lap races across every course. Last place is eliminated each round. Final 2 racers settle it on the bonus course | The best mode. Highest tension-per-minute |
| **Split-screen** | 2 players | Optional |
| **Network** | Modem / IPX / serial (PC) | Skip — use WebRTC or nothing |

**Catch-up mode:** Every mode had a toggleable rubber-banding option. Keep this — it's what made
8-car grids stay exciting.

---

## 3. Driving styles

Three selectable handling models. This was a menu toggle, not a difficulty slider — the physics
genuinely changed.

| Style | Behaviour | Implementation |
|---|---|---|
| **Arcade** | Heavy grip, forgiving, car sticks to road, crashes barely punish | `lateralGrip: high`, collision damping high, no spin-out |
| **Wild** | *SE-exclusive.* Exaggerated slides, floaty, chaos | `lateralGrip: low`, `driftFactor: high`, reduced angular damping |
| **Simulation** | Weight transfer, real spin-outs, punishing | `lateralGrip: medium`, enable understeer/oversteer curve |

Practical tip: don't build three physics engines. Build one with a parameter block and swap the
constants:

```js
const HANDLING = {
  arcade: { grip: 5.0, driftGrip: 2.0, steerRate: 2.4, angularDamp: 4.0, crashPenalty: 0.2 },
  wild:   { grip: 2.2, driftGrip: 0.5, steerRate: 3.2, angularDamp: 1.2, crashPenalty: 0.4 },
  sim:    { grip: 3.5, driftGrip: 0.8, steerRate: 1.8, angularDamp: 2.5, crashPenalty: 0.9 },
};
```

---

## 4. Tracks

Eight core courses, each themed on a country. Circuits, not open roads — that was a deliberate break
from NFS 1.

| Original | Setting | Character | Your equivalent (rename, keep the theme) |
|---|---|---|---|
| **Proving Grounds** | Norway | Pure racetrack. Tunnel section with flickering lights | "North Circuit" — the tutorial track. Fast, clean, wide |
| **Outback** | Australia | Futuristic desert, long straights | "Redlands" — top-speed track |
| **Mystic Peaks** | Nepal | Mountains, temples, narrow, altitude | "Highspire" — technical, cliff drops |
| **Mediterraneo** | Greece | Island coast, whitewashed towns | "Isola" — mid-difficulty, scenic |
| **Pacific Spirit** | Canada | Forest, coastal, rain-slick | "Evergreen" — grip variation |
| **Metropolis** | — | Urban, night | "Downtown" — night race, neon |
| **Last Resort** | Mexico *(SE exclusive)* | Coast → rainforest → volcano → step pyramids | "Cenote" — the showpiece. Four biomes in one lap |
| **Monolithic Studios** | USA (bonus/hidden) | Movie backlot. Dinosaur set, prop buildings, deliberately absurd | "Backlot" — unlockable joke track. Keep the absurdity |

**SE also added:** Mirrored and Reverse variants of every track. This is the cheapest content
multiplier in game design — one flag, double the track count. Build it in from day one (negate X
axis / reverse waypoint order).

**Track design DNA:** wide roads, generous run-off, huge jumps at crests, scenery that's readable at
200 km/h. Not technically realistic. Every track had at least one "wow" moment — a jump, a tunnel, a
waterfall pass.

---

## 5. Cars

Eight base + four in SE + three bonus. All supercars and concept cars — no economy cars. Ford GT90
and Ford Indigo were near-mythical concepts; the McLaren F1 was the fastest production car on earth
at the time.

> ⚠️ **Legal note:** Real car names and body shapes are trademarked and design-protected. EA paid for
> those licenses. Build originals — but keep the *archetypes*, which is where the feel actually lives.

| Archetype | Original example | Your fictional version | Stats profile |
|---|---|---|---|
| Race prototype | Lotus GT1 | "Vantis GT-R" | Top grip, low top speed |
| Hypercar king | McLaren F1 | "Meridian F" | Highest top speed, twitchy |
| Italian exotic | Ferrari F50 | "Serrano V12" | Balanced, best all-rounder |
| 90s wedge | Jaguar XJ220 | "Kestrel 220" | Heavy, fast, poor braking |
| Concept oddity | Ford GT90 | "Prism GT" | Weird proportions, sharp turn-in |
| Open-top concept | Ford Indigo | "Halcyon Open" | Featherweight, no downforce |
| German outlier | Isdera Commendatore | "Ostmark C-12" | Understeer, huge power |
| Entry car | Lotus Esprit V8 | "Sable V8" | The starter car |

**Tuning menu** (this existed and is worth copying — it was rare in 1997): paint colour, gear ratios,
tires, spoiler.

**Showcase mode:** The game had a separate browsable gallery with photos, videos, specs, and
manufacturer history for each car. For your version — a stylized 3D turntable with fictional lore.
Cheap to build, huge for atmosphere.

---

## 6. Complete cheat code list

Typed at the **main menu** (some work on any screen). These are functional strings, not copyrightable
expression — you can reuse the exact words in your game as an homage.

### Gameplay modifiers

| Code | Effect |
|---|---|
| `PIONEER` | Upgrades every car to "Pioneer" engines — much faster acceleration and better handling |
| `RUSHHOUR` | Floods the track with civilian traffic |
| `SLIP` | Slippery, low-traction roads |
| `RAIN` | Rain on Proving Grounds and Mystic Peaks (non-3dfx builds) |
| `CHASE` | All opponent cars follow you wherever you drive |
| `ROADRAGE` | Honk the horn (`H`) and cars ahead of you crash |
| `SLOT` | In Arcade or Wild mode the car auto-steers itself around the track |
| `SILSPD` | Enter as your name after setting a track record — your car becomes heavier next race |
| Hold `N` while loading | Night race |

### Unlocks

| Code | Effect |
|---|---|
| `HOLLYWOOD` | Unlocks bonus track — Monolithic Studios |
| `FZR2000` | Bonus car — FZR 2000 |
| `TOMBSTONE` | Bonus car — Tombstone (Daytona racer) |
| `BOMBER` | Bonus car — Bomber BFS |

### Visual / joke

| Code | Effect |
|---|---|
| `MAD` | Flying cows replace tire smoke (3dfx only) |
| `KCJONES` | Rainbow-coloured car + horizon (3dfx only) |
| `REXHOUR` | All traffic becomes T-Rexes |
| `REXRAGE` | Dinosaur traffic + road rage combined |
| `MADLAND` | Drive an outhouse |

### Drive-anything codes (`GO##` / `DRIVE##`)

Numbers roughly 18–51. Turns your vehicle into any civilian or scenery object.

| Code | Vehicle |
|---|---|
| `SCHOOLZONE` / `BUS` | School bus |
| `VIP` / `DRIVE30` | Limousine |
| `GO19` | Pickup truck |
| `GO21` | Tractor trailer / semi |
| `GO31` | Army truck |
| `GO33` | Snow truck |
| `GO40` | Wooden box |
| `GO41` | Hand cart |
| `GO42` | Wooden stand |
| `DRIVE31` | Citroën 2CV |
| `DRIVE36` | Cart |
| `DRIVE37` | Outhouse |
| `DRIVE38` | T-Rex |
| `DRIVE39` | Cowboy wagon |
| `DRIVE44` | Log |
| `DRIVE45` | Monorail |
| `DRIVE46` | Hover police |
| `DRIVE47` | UFO |
| `DRIVE48` | Sewage truck |
| Named codes | `MERCEDES`, `BMW`, `VOLVO`, `MIATA`, `QUATTRO`, `VWBUG`, `VANAGON`, `JEEPYJ`, `LANDCRUISER`, `SEMI`, `SNOWTRUCK`, `ARMYTRUCK` |

**Other tricks:** `TAB` during a race saved a screenshot to the desktop. Holding key sequences during
track load cycled through nine camera angles.

*(Some codes floating around online are wrong or original-NFS2-only rather than SE. The tables above
are the cross-verified set.)*

---

## 7. Cheat system — implementation spec

Don't hardcode these. Build one registry so adding codes later costs nothing.

```js
const CHEATS = {
  // modifiers
  pioneer:   { type: 'flag', apply: s => s.engineTier = 'pioneer' },
  rushhour:  { type: 'flag', apply: s => s.trafficDensity = 4.0 },
  slip:      { type: 'flag', apply: s => s.surfaceGrip *= 0.35 },
  rain:      { type: 'flag', apply: s => s.weather = 'rain' },
  chase:     { type: 'flag', apply: s => s.aiMode = 'follow_player' },
  roadrage:  { type: 'flag', apply: s => s.hornWeapon = true },
  slot:      { type: 'flag', apply: s => s.autoSteer = true },
  // unlocks
  hollywood: { type: 'unlock', target: 'track:backlot' },
  // vehicle swaps
  go40:      { type: 'vehicle', target: 'prop_woodenbox' },
  drive47:   { type: 'vehicle', target: 'prop_ufo' },
};
```

**Input capture:** buffer keystrokes on the menu screen, flush on any non-alpha key or after ~2s
idle, match lowercase against the registry. Play a confirmation sound — the audio feedback is 60% of
why cheat codes felt magical.

**Design rule worth stealing:** none of these cheats were hidden behind a "Cheats" menu. There was no
cheat menu. You typed a word at the main screen and something absurd happened. That secrecy is the
entire appeal — don't build a cheat UI.

---

## 8. Build priority

1. **Vertical slice** — one car, one oval track, three handling modes, working speedometer. If Arcade
   vs Wild doesn't *feel* different here, nothing else matters.
2. **Race loop** — 8-car grid, lap counter, positions, catch-up AI, finish screen.
3. **Content** — 3 tracks, 4 cars, plus mirror/reverse flags (= 12 track variants from 3 tracks).
4. **Modes** — Tournament points system, then Knockout.
5. **Cheat registry** — half a day's work, enormous payoff.
6. **Polish** — Showcase gallery, tuning menu, night mode, engine audio.

**Audio warning:** engine sound is disproportionately important in arcade racers. Layer 3–4 looping
samples cross-faded by RPM. Getting this wrong makes a technically good game feel dead.

---

## 9. Legal summary

| Safe | Not safe |
|---|---|
| Game mechanics, rules, modes | EA's model files, textures, audio, track meshes |
| Track *themes* (volcano, temple, studio backlot) | Extracting anything from the original game files |
| Handling model concepts | The "Need for Speed" name or logo |
| Cheat code words | Real manufacturer names, logos, licensed car body shapes |
| Being visibly inspired by it | Redistributing any of the above |

Personal use lowers practical risk but doesn't change any of the above. Building original assets is
both the safe path and the more satisfying one.
