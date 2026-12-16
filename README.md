# Solar Sandbox

An interactive 2D gravity simulator of the Solar System that runs in the browser. The Sun and the eight planets start where they really are today and move under Newtonian gravity. You can add asteroids, moons, comets, stars and black holes and watch what happens.

Nothing is pre-animated: every orbit comes from the gravity calculation.

- Plain HTML, CSS and JavaScript with HTML Canvas
- No libraries, no build tools, no backend
- The whole app ships as one self-contained file: `dist/index.html`

---

## Quick start

**Just run it:** open `dist/index.html` in any modern browser (Chrome, Edge, Firefox, Safari). That's it.

**Change the code:** edit the files in `src/`, then rebuild:

```bash
python3 build.py
```

This writes a fresh `dist/index.html`. Refresh the browser to see your changes.

---

## Features

### The Solar System
- Sun, Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus and Neptune
- Real masses, mean radii, orbital distances, eccentricities, orbital periods, rotation periods and axial tilts (NASA data)
- Planets start at their real positions for today's date
- Every body pulls on every other body, so planets disturb each other

### Viewing modes
| Mode | What it does |
|---|---|
| **True scale** | Sizes and distances share one scale. Planets are smaller than a pixel when zoomed out, so they show as points with locator rings. |
| **Exploration** | Squashes distances from the Sun (`r' = 1 AU · (r / 1 AU)^p`) so the whole system fits on screen. Labelled "not to scale". |
| **Visual enlargement** | Draws small bodies bigger on screen (Auto, ×10, ×100, ×1000). Mass, radius and collisions are not changed. Labelled at the top of the screen. |
| **Compare planet sizes** | A separate view with the Sun and planets side by side at their true relative radii. |

### Adding objects
- **Types:** asteroid, small planet, moon, comet, dwarf planet, star, black hole
- **Settings:** name, type, mass, radius, density, colour, surface style, position, velocity, how many, scatter
- **Click to place:** click drops the object into a circular orbit around whatever dominates that spot
- **Drag to throw:** drag sets direction and speed. 100 px = circular-orbit speed, 141 px = escape speed (shown as circles)
- **Trajectory preview** while dragging, with impact warnings
- **Exact placement:** type X/Y (AU) and Vx/Vy (km/s), or let it fill in circular-orbit velocity

### One-click experiments
- Asteroid near Earth (with a countdown to closest approach)
- Second star (a red dwarf on a fly-by)
- Black hole (10 Suns' worth of mass, falling in from 40 AU)
- Asteroid belt generator (up to 1,000 asteroids, around the Sun or any selected body)
- Random object
- Real objects: the Moon, Pluto, Ceres, Halley's Comet

### Interactions
- Collisions merge bodies, keeping total mass and momentum (can be turned off)
- Objects fall into the Sun, get swallowed by black holes, or escape the system
- Event log of collisions, escapes and additions

### Inspector (click any body)
- Mass, radius, diameter, density, position, velocity, speed, distance from the Sun
- What it orbits, semi-major axis, eccentricity, orbital period (compared with NASA's value)
- Rotation period and axial tilt, with a spinning globe
- Live chart of distance and speed over time
- Mass ×10 / ÷10 buttons, edit name, mass, radius and colour
- Follow with the camera, predict its path, or remove it

### Other
- Speed from real time up to 100 years per second
- Adjustable time step (10 s to 5 days)
- Toggles for labels, trails, velocity vectors, gravity vectors, distance rings, event horizons
- Save scenarios in the browser, or export/import them as JSON
- Works on phones and tablets (drag, pinch to zoom)

---

## Controls

| Action | Mouse / touch | Key |
|---|---|---|
| Pan | Drag empty space | |
| Zoom | Scroll wheel / pinch | `+` `-` |
| Select a body | Click it | |
| Follow a body | Double-click it | `F` |
| Play / pause | ▶ button | `Space` |
| Slower / faster | « » buttons | `[` `]` |
| Reset camera | | `C` |
| True scale / exploration | | `E` |
| Labels / trails | | `L` / `T` |
| Velocity / gravity vectors | | `V` / `G` |
| Remove selected body | | `Delete` |
| Cancel / close | | `Esc` |

---

## How the physics works

**Gravity.** Newton's law between every pair of bodies:

```
F = G · m1 · m2 / r²        G = 6.6743 × 10⁻¹¹ m³ kg⁻¹ s⁻²
```

All quantities are SI units (metres, kilograms, seconds).

**Integrator.** Kick–drift–kick leapfrog, which is the same as velocity Verlet:

```
v = v + a · dt/2      (half kick)
x = x + v · dt        (drift)
a = gravity(x)        (recompute forces)
v = v + a · dt/2      (half kick)
```

Leapfrog keeps energy stable over long runs, so orbits don't spiral in or out. The Physics panel shows the energy drift live; it is usually around 10⁻⁹.

**Safeguards**
- **Adaptive step:** the step never goes above your setting, and shrinks to 8% of the shortest pairwise dynamical time `√(r³ / G(m1+m2))` during close encounters. The minimum is 0.5 s.
- **Softening:** closer than the two radii added together, the force grows linearly (like inside a uniform ball) instead of shooting to infinity.
- **Swept collision test:** checks the path each pair travelled during a step, so fast objects can't skip through each other.
- **Time budget:** if the computer can't keep up, the simulation slows down instead of taking bigger, less accurate steps. A badge says when this happens.
- **Fast mode (optional):** skips gravity between two bodies lighter than 10²¹ kg, which speeds up big asteroid belts a lot.

**Collisions.** Perfectly inelastic merges. Mass and momentum are conserved exactly, and the new radius keeps the total volume. A black hole always absorbs whatever crosses its event horizon, even with collisions turned off.

**Escapes.** A body counts as escaping when it is more than 60 AU out and moving faster than escape speed. Bodies beyond 20,000 AU are removed.

### What's simplified
- **2D only:** orbits are flattened onto the plane of Earth's orbit, so inclinations are ignored.
- **Rotation is visual:** real periods and tilts, but no tides or spin effects on gravity.
- **Black holes are Newtonian point masses:** no relativity. The event horizon uses the Schwarzschild radius `2GM/c²`. The glowing disc is decoration.
- **Comet tails, planet rings and the Sun's glow** are visual only.
- **Collisions** don't break bodies into fragments.

---

## Data sources
- **NASA NSSDCA Planetary Fact Sheets:** masses, volumetric mean radii, semi-major axes, eccentricities, sidereal orbital and rotation periods, obliquities. https://nssdc.gsfc.nasa.gov/planetary/factsheet/
- **JPL "Approximate Positions of the Planets" (Standish):** mean longitude and longitude of perihelion, used only to put each planet in the right place on its orbit for today's date.
- The Moon is placed from its mean longitude and perigee, and Halley's Comet from its 1986 perihelion. Ceres' starting position on its orbit is illustrative.

---

## Project structure

```
solar-sandbox/
├── build.py              # joins src/ into dist/index.html
├── dist/
│   └── index.html        # the finished app (open this)
├── src/
│   ├── template.html     # page layout and CSS
│   ├── 00-core.js        # constants (G, AU…), helpers, number formatting
│   ├── 01-data.js        # NASA planet data, presets, object defaults
│   ├── 02-physics.js     # N-body gravity, leapfrog integrator, collision detection
│   ├── 03-world.js       # bodies, solar system set-up, merges, orbits, spawning, save/load
│   ├── 04-textures.js    # procedural planet surfaces and spinning globes
│   ├── 05-view.js        # camera, zoom/pan, true-scale and exploration transforms
│   ├── 06-render.js      # draws each frame on the canvas
│   ├── 07-predict.js     # trajectory prediction, click-and-drag placement
│   ├── 08-ui.js          # panels, inspector, object creator, scenarios
│   └── 09-main.js        # start-up, mouse/touch/keyboard input, main loop
└── test/
    ├── physics.test.js   # physics tests (Node)
    └── checklist.py      # browser tests (Playwright)
```

The files load in number order and share one scope, so later files can use anything from earlier ones. The physics files (00–03) don't touch the page at all, which is why they can be tested in Node.

### Where to start reading
1. `02-physics.js`: the whole gravity engine is about 170 lines. `computeForces()` and `step()` are the core.
2. `03-world.js`: `buildSolarSystem()` turns NASA data into starting positions; `advance()` runs the physics each frame.
3. `09-main.js`: `frame()` is the main loop (physics → camera → draw → UI).

---

## Tests

**Physics tests** (needs Node.js):

```bash
node test/physics.test.js
```

These check that Earth's year comes out at about 365.26 days, Mercury's at about 88 days and the Moon's at about 27.3 days. They also check energy and momentum conservation, mass changes, collisions, fast objects that would tunnel through the Sun, black hole fly-bys, and save/load.

**Browser tests** (needs Python and Playwright):

```bash
pip install playwright
playwright install chromium
python3 build.py
python3 test/checklist.py
```

These click through the real interface to check that:
- planets move by gravity (with the Sun removed, Earth flies straight)
- changing a mass changes other orbits
- adding an object disturbs its neighbours
- pause, resume, zoom, pan, reset and restart work
- true-scale mode never changes physical sizes or distances

---

## Ideas for extending it

- **Add a planet or moon preset:** add an entry to `PRESET_DATA` in `01-data.js` and a button with `data-preset="yourkey"` in `template.html`.
- **New surface style:** add a `case` in `paintTexture()` in `04-textures.js` and an entry in `LOOK_OPTIONS`.
- **Go 3D:** give bodies a `z` and `vz`; the physics loop in `02-physics.js` extends directly.
- **Faster big belts:** replace the all-pairs loop with a Barnes–Hut tree.
