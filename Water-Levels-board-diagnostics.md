[Home](Home) › [Home Assistant](Home-Assistant) › [Water](Water-Dashboard)

# Water › Levels board diagnostics

Debug level, reset reason and loop time for the water-levels Marine Board.

> ⚠️ Not yet verified on board.

## How to get there
HA → **Water** → section **Levels board diagnostics** · `http://192.168.0.20:8123/lovelace-water/main`

## What it does
Change **Debug level** → sets the board's log verbosity (0–3).

## Before you start
Levels board online

## What you should see
Level, reset reason and loop time once the levels board is on the LAN. Ids are `saloon_water_levels_*` (area Saloon + device Water Levels + name). Confirm on first registration.
