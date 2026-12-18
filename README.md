# Gridlock Bay — Traffic Escape Puzzle

A polished, dependency-free traffic-jam puzzle game for desktop and mobile. Tap cars to send them down their lane: clear the road, pick up waiting passengers in dispatch order, and keep the combo alive.

**Play:** https://siddiqisulaiman70.github.io/gridlock-bay/

## The loop

- Passengers wait at the **ferry stop** at the top of the screen — each one wears the colour of the vehicle they need.
- Cars sit in the 3D parking lot with an arrow painted on the roof showing their exit lane. Tap a car when its road is clear and it drives out.
- Only the **front colour** boards. A matching car picks up passengers, a wrong colour leaves empty and breaks the combo.
- Every vehicle has a **seat limit** — a ride can never carry more people than it has seats.

## New rules

| Rule | What it does |
| --- | --- |
| **Seat limit** | Compact cars take 2, vans 3, buses 4, double-deckers 6. A group can need two vehicles of the right colour. |
| **Partial boarding** | A big car may only take part of a waiting group — the rest keep waiting for another car of that colour. |
| **VIP traveller** | Marked with a gold star. Only boards a vehicle with **4+ seats**, so the bus must be saved for them. |
| **Rusty car** | Needs two taps: the first jump-starts the engine, the second drives it out. |
| **Locked car** | The badge shows how many cars must leave before it unlocks. |
| **Gold car** | Wildcard — boards passengers of any colour, VIPs included. |
| **Full load** | A vehicle that leaves with every seat taken pays an extra bonus. |

## Boosters

- **Undo** — reverts the last action (3 free per level, then 40 coins).
- **Crane** (120) — tows a blocking car away.
- **Repaint** (90) — repaints a car to the colour that is boarding now.
- **Seats** (85) — fits two extra seats to a chosen vehicle.
- **Swap** (65) — trades the colours of two vehicles.

## Features

- **True 3D scene** — a hand-written perspective engine (look-at camera, painter's algorithm, real light direction) renders the pier, the traffic and the vehicles in a glossy toy style. Rounded body panels, windscreens and side windows painted on affine planes, round headlamps and tail lights, alloy wheels, roof pods, a chrome bumper and the roof arrow all sit on real 3D volumes with shadows and depth sorting. Double-deckers get a taller body with two window rows. No 3D library, no WebGL dependency.
- **Toy passengers** — bubbly figures with hair caps and glossy bodies in the dispatch queue, and little waving riders on the roofs of departing vehicles.
- **80 handcrafted levels** across 8 themed districts, each with its own palette, skyline and weather.
- **3-star scoring** (board everyone / 60% / clear the lot), combo multipliers, perfect-dispatch bonus, daily coins and saved progress.
- **Zero dependencies** — plain HTML, CSS and Canvas 2D used as a rasteriser for the 3D engine. No build step, no external assets.
- Fully playable with mouse or touch; responsive portrait and landscape layouts.

## Controls

- **Click / tap** a car to send it out.
- **Esc** pauses; **Ctrl/Cmd+Z** undoes.

## Local development

Serve the folder with any static server:

```sh
cd gridlock-bay
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.
