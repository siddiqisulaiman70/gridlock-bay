# Gridlock Bay — Traffic Escape Puzzle

A polished, dependency-free traffic-jam puzzle game for desktop and mobile. Tap cars to send them down their lane: clear the road, pick up passengers in dispatch order, and keep the combo alive.

**Play:** https://siddiqisulaiman70.github.io/gridlock-bay/

## Features

- **80 handcrafted levels** across 8 themed districts, each with its own palette, skyline and weather.
- **Dispatch queue** — only the next color group boards. Send the wrong car and it leaves empty.
- **Special vehicles** — rusty cars need two taps, locked cars wait for N departures, gold cars are wildcards, trucks carry four passengers.
- **Boosters** — free undos, crane (tow any car) and repaint (match the next color).
- **3-star scoring**, combo multipliers, perfect-clear bonuses, daily coins and saved progress.
- **Zero dependencies** — plain HTML, CSS and Canvas 2D. No build step, no external assets.
- Fully playable with mouse or touch; responsive portrait and landscape layouts.

## Controls

- **Click / tap** a car to send it out.
- **Undo** reverts the last action (3 free per level, then 40 coins).
- **Crane** tows a blocking car away for 120 coins.
- **Repaint** changes a car to the next dispatch color for 90 coins.
- **Esc** pauses; **Ctrl/Cmd+Z** undoes.

## Local development

Serve the folder with any static server:

```sh
cd gridlock-bay
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.
