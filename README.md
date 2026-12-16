# Proximity Operations Trainer

A browser simulator for building intuition about spacecraft rendezvous and proximity operations (RPO).

**Play it:** https://fractalated.github.io/rpo-trainer/

You fly a small spacecraft near a space station in a circular, ISS-like orbit. The motion follows the
Clohessy–Wiltshire (Hill) equations, so orbital mechanics produces the familiar surprises: thrust toward
the station and you rise and fall behind; drop lower and you drift ahead.

## Features

- **Tutorial** – eight short hands-on lessons in orbital mechanics for beginners: riding along with the
  station, lower is faster, why thrusting at the target backfires, braking to catch up, radial loops and safe
  aborts, why only the V-bar is free parking, trading time for fuel, and a first guided docking. Each lesson
  asks you to predict, try it, then explains what happened.

- **Guidance** – solves the CW equations for the burn that reaches the target in a chosen transfer time,
  then tells you which way to rotate, how long to thrust, and when to coast.
- **Coast path** – where you'll drift over the next orbit if you do nothing.
- **Burn preview** – where a small push in the direction you're pointing would send you.
- **Orbit timing** – dots every ⅛ orbit along the planned and coast paths, and an orbit dial showing the
  station circling a to-scale Earth, the planned transfer as an arc, and the day/night sides with time to the next sunset or sunrise.
- **Waypoints** – click to set a hold point and see which positions are free to hold (the V-bar) and which aren't.
- Several starting scenarios, adjustable time warp, and a practice mode with unlimited Δv.

## Controls

| Key | Action |
| --- | --- |
| A / ← , D / → | Rotate |
| W / ↑ | Thrust |
| Space | Pause / resume |
| P | Re-plan the transfer |
| Click / Esc | Set / clear waypoint |
| + / − / wheel | Zoom |
| [ / ] | Time warp |
| R | Restart |

**Phones and tablets:** on a touch screen, on-screen buttons replace the keys: ⟲ ⟳ to rotate, hold THRUST,
▶/⏸ to start or pause. Tap to set a waypoint, tap the station to clear it, and pinch to zoom. On a phone the
guidance floats over the view, and ☰ opens the settings and info.

## Running locally

It's a single self-contained file: open `index.html` in any browser.
