[Home](Home) › [Home Assistant](Home-Assistant) › [Engine room](Engine-room-Dashboard)

# Engine room › Firmware diagnostics

Per-board debug-level selector (0–3), last reset reason and main-loop time for the Port and Starboard Marine Boards.

> ❌ Known broken — see the issue tracker.

## How to get there
HA → **Engine** → section **Firmware diagnostics** · `http://192.168.0.20:8123/lovelace-engine/main`

## What it does
Change **Debug level** → sets the board's runtime log verbosity (0 = quiet … 3 = verbose); no effect on charging.

## Before you start
Both Marine Boards online (#11)

## What you should see
Rows show the level, a reset reason like `Power on` and loop time in ms. Currently broken: the reset-reason rows point at `text_sensor.*` ids that HA never creates (ESPHome text sensors appear as `sensor.*`). Tracked in #163.
