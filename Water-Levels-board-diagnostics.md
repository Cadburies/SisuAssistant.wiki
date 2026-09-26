[Home](Home) › [Home Assistant](Home-Assistant) › [Water](Water-Dashboard)

# Water › Levels board diagnostics

Debug level, reset reason and loop time for the water-levels Marine Board.

> ❌ Known broken — see the issue tracker.

## How to get there
HA → **Water** → section **Levels board diagnostics** · `http://192.168.0.20:8123/lovelace-water/main`

## What it does
Change **Debug level** → sets the board's log verbosity (0–3).

## Before you start
Levels board online (#2)

## What you should see
Currently broken: board not yet on the LAN, and the reset-reason row points at a `text_sensor.*` id HA never creates. Tracked in #163.
