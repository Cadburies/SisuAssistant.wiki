[Home](Home) › [Home Assistant](Home-Assistant) › [Sisu](Sisu-Vessel-board)

# Sisu › Cameras view

Full-size camera view: toggle Forward and/or Aft; one stream fills the screen, both show side by side.

## How to get there
HA → **Sisu** → top tab **Cameras** · `http://192.168.0.20:8123/lovelace/cameras`

## What it does
Tap **Forward** / **Aft** toggles to choose which streams show. **Reinit forward** / **Reinit aft** reload that camera's ONVIF entry after a power cycle and set its clock.

## What you should see
With neither selected: `Select Forward and/or Aft above to view.`; selected streams show live video when the cameras are reachable.
