# Fuga nel traffico

**English** | [Italiano](README.it.md)

A 3D driving game in the browser: eight cars, nine roads inspired by nine Italian regions, five kilometres of traffic to dodge. The title means "Escape through traffic".

**[Play now](https://chircoff.github.io/fuga-nel-traffico/?lang=en)** on a computer or a phone, with nothing to install.

![A yellow Delta racing along the Ligurian coast](images/race-liguria.jpg)

## Contents

- [How to play](#how-to-play)
- [Game flow](#game-flow)
- [Inside a race](#inside-a-race)
- [The cars](#the-cars)
- [The regions](#the-regions)
- [How it works](#how-it-works)
- [Screens and phones](#screens-and-phones)
- [Performance](#performance)
- [Run it locally](#run-it-locally)

## How to play

You win by reaching the finish line, 5,000 metres away, before losing all five lives. The more cars you skim past and jump over, the more points you score.

| Action | Keyboard | Phone |
| --- | --- | --- |
| Steer | `←` `→` or `A` `D` | Drag the wheel, or tilt the phone |
| Accelerate | `↑` or `W` | Gas pedal |
| Brake | `↓` or `S` | Brake pedal |
| Nitro | `Space` | NOS button |
| Horn | `H` | Horn button, or centre of the wheel |
| Pause | `P` or `Esc` | Button at the top |
| Music | `M` | Button at the top |

The horn really works: if there is room, the car ahead moves over.

## Game flow

```mermaid
flowchart TD
    H[Home] -->|Play| A[Showroom]
    H -->|Drive again| G[Race]
    A -->|Choose the track| M[Map of Italy]
    M -->|Start| G
    G --> F[Race over]
    F -->|Next region| G
```

The bar at the top switches between Home, Cars and Track while you choose. From the pause and race over screens you can restart, change car, change track or go back home.

**Home.** "Drive again" appears after your first race and starts the last car on the last track. The last button at the bottom switches between English and Italian.

![The home screen with the title and the chosen car](images/home.jpg)

**Showroom.** The car stands on a platform: drag to turn it, change its colour and read its spec sheet. Cars are sorted by difficulty.

![The red spider in the showroom with its spec sheet](images/showroom.jpg)

**Map.** A relief model of Italy on a wooden table, with one landmark for each region. The panel shows what you will see along the road and your best score on that track.

![The relief model of Italy with its nine regions](images/map.jpg)

## Inside a race

A race is a small state machine. The state decides what gets updated on every frame.

```mermaid
stateDiagram-v2
    [*] --> Countdown
    Countdown --> Driving: Go!
    Driving --> Paused: key, phone rotation or tab change
    Paused --> Driving: Resume
    Driving --> Won: 5,000 m
    Driving --> Lost: no lives left
    Won --> [*]
    Lost --> [*]
```

While driving, every frame follows the same order:

1. **Controls:** reads the keys, the wheel or the phone's tilt.
2. **Physics:** works out speed, steering, slope and jumps.
3. **Traffic:** updates distances, turn signals and lane changes.
4. **Contacts:** checks crashes, near misses and collected bonuses.
5. **Scene:** moves the camera, the lights and the hair in the wind.
6. **Road:** creates what is coming up and removes what has gone by.
7. **Output:** updates the dashboard and the sounds, then draws.

### What you meet

| Item | Effect |
| --- | --- |
| Tunnels | They change light, echo and noise. Veneto has none |
| Roadworks | They close one or two lanes. Cones fly away, barrels and diggers cost a life |
| Yellow ramps | You jump over the traffic |
| Blue canister | Refills nitro by 35 |
| Shield | 8 seconds of protection |
| Hourglass | Slows time down for 4.5 seconds |
| Double points | For 10 seconds |
| Heart | One extra life, if you have lost any |
| Rest areas | About every thousand metres, with a few surprises |

Traffic grows with distance: it starts with 6 vehicles around you and reaches 15, including cars, trucks and coaches.

### Scoring

`points = (metres driven + bonus) × car multiplier`

- **Near miss:** 100 points, multiplied by the combo if you skim more cars within 3 seconds.
- **Jumping over a vehicle:** 250 points.
- **Staying in the air:** about 300 points per second.
- **Finding a secret:** 500 points.

A crash costs one life and almost half your speed, then gives you 3 seconds of invulnerability.

<details>
<summary>The five secrets (spoilers ahead)</summary>

1. Honk at the man having a pee in a rest area.
2. Honk when Santa's sleigh flies by.
3. Find the UFO abducting a cow.
4. Jump over a coach.
5. Unlock the golden car: seven quick taps on the dashboard, or ↑ ↑ ↓ ↓ ← → ← → B A.

</details>

## The cars

Difficulty depends on the car: faster ones leave less time to react but are worth more points. These are the speeds reached in the game, on flat road.

| Car | Difficulty | Speed | With nitro | Points |
| --- | --- | --- | --- | --- |
| Fiat Panda 45 (1980) | Easy | 144 km/h | 202 km/h | ×1 |
| Fiat 500 Abarth 695 SS (1964) | Easy | 140 km/h | 209 km/h | ×1.05 |
| Alfa Romeo Junior Ibrida (2024) | Challenging | 205 km/h | 266 km/h | ×1.3 |
| Mini Cooper (2018) | Challenging | 209 km/h | 274 km/h | ×1.35 |
| Lancia Delta HF Integrale (1991) | Hard | 220 km/h | 288 km/h | ×1.5 |
| BMW 135i Coupé (2008) | Hard | 248 km/h | 317 km/h | ×1.65 |
| Porsche 911 Carrera S (2019) | Expert | 266 km/h | 335 km/h | ×1.85 |
| Spider V8 (2019) | Expert | 281 km/h | 346 km/h | ×2 |

## The regions

| Region | What you see |
| --- | --- |
| Tuscany | Leaning Tower of Pisa, Florence Cathedral, San Gimignano |
| Lazio | Colosseum, St Peter's, Roman aqueducts |
| Veneto | St Mark's, Rialto, Burano and the lagoon |
| Campania | Vesuvius, Positano, the Faraglioni rocks |
| Puglia | Trulli houses, Castel del Monte, Ostuni |
| Sicily | Etna, Temple of Concordia, Noto |
| Trentino-South Tyrol | Dolomites, mountain huts, cable car |
| Piedmont | Mole Antonelliana, Langhe hills, Monviso |
| Liguria | Cinque Terre, Portofino, the Genoa lighthouse |

Each region has its own bends, slopes, vegetation and light. In Piedmont you drive in the evening.

![A 911 among the vineyards of Piedmont at dusk](images/race-piedmont.jpg)

## How it works

The whole game is one file, `index.html`: page, style and code. There are no 3D models, photos or audio files to download, because shapes, surfaces and sounds are generated by the code at startup. Only [three.js](https://threejs.org/) 0.160 and the Saira fonts come from outside.

| File | Purpose |
| --- | --- |
| `index.html` | The complete game |
| `manifest.webmanifest` | Lets you install it on the Home Screen |
| `icon.png` | The icon |
| `README.md`, `README.it.md` | This page, in English and Italian |
| `images/`, `immagini/` | The screenshots in English and Italian |

### The road

The road is a mathematical function. Given the distance driven, sums of sines and cosines return the position, bend and slope at that point. Cars, traffic, guardrails and landmarks use just two coordinates: how far ahead they are and how far to the side.

The asphalt is built in 80-metre sections shortly before it is needed and removed once you have passed. Tunnels, roadworks and ramps are created about 800 metres ahead.

### The car models

Each car is described by a sheet of proportions and profiles. A shared function, `makeHard`, turns it into a continuous body, windows, cabin, wheels and lights, then each model adds its own details. The paint has a glossy clear coat that reflects the surroundings.

### The traffic

Every vehicle keeps its distance from the one ahead, signals before changing lane, checks that there is room and stays out of lanes closed by roadworks. Vehicles that leave the scene are reused.

### The sounds

Engine, effects and music are synthesised with the Web Audio API. The engine sound follows revs and gears and has a different tone for each car. The music is a small sequencer running at 112 beats per minute.

### The languages

The game is in Italian and English. The first time, it follows your browser's language, then it remembers your choice. To open it directly in one language, add `?lang=en` or `?lang=it` to the address.

In the code the texts are written in Italian, and the `EN` dictionary at the top of `index.html` holds the translations. Switching happens on the fly, without reloading the page: numbers, spec sheets and the names of the seas on the map change too. Road signs stay in Italian, because you are driving in Italy.

### Saved data

Your car, last track, language and best scores stay in the browser's storage, on your device. The game has no server and sends your scores to no one. To download three.js and the fonts, the browser contacts jsDelivr and Google Fonts.

## Screens and phones

In landscape the road fills the screen and the controls sit at the sides. In portrait the dashboard takes the lower part.

![The race on a phone in landscape](images/phone-landscape.jpg)

<img src="images/phone-portrait.jpg" alt="The race on a phone in portrait" width="300">

When you rotate the phone, the game recalculates its layout and pauses, so you can start again calmly.

**Full screen**

- **Android and iPad:** "Full screen" button on the home and pause screens, if the browser allows it.
- **iPhone:** Safari does not offer full screen to pages like this one. The recommended way is Share, then "Add to Home Screen", and opening the game from its icon. In landscape there is also "Hide the bar", not yet verified on a real iPhone.

## Performance

- **Fewer objects to draw:** static parts that share a material are merged, and repeated trees and roadside items are drawn in groups.
- **Lighter on phones:** no glow effect, shadows updated every other frame, map prepared only when you open it.
- **Automatic resolution:** if frames slow down for two checks in a row, the resolution drops one step. If that did not help, it goes straight back up.

```mermaid
flowchart TD
    M[Measure the frames] --> L{Slow twice in a row?}
    L -->|No| M
    L -->|Yes| B[Lower the resolution]
    B --> Q{Any better?}
    Q -->|Yes| M
    Q -->|No| R[Raise it again and wait 90 s]
    R --> M
```

## Run it locally

All you need is a small web server and an internet connection for three.js:

```bash
git clone https://github.com/Chircoff/fuga-nel-traffico.git
cd fuga-nel-traffico
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

The site is served by GitHub Pages: every change to the `main` branch goes live by itself shortly after.

---

A hobby project, not affiliated with any car maker. Names and trademarks belong to their respective owners.
