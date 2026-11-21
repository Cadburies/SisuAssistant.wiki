[Home](Home) › [Sisu Nav](Sisu-Nav-App) › [Layers](Sisu-Nav-Layers)

# Sisu Nav › Layers picker

Overlay picker for every map layer (wind, sky, AIS, bathymetry, currents, cables, marks, saved chart coverage, ensembles, waves, POI, aircraft, satellites). The Chart section sets the Poseidon detail preset and the chart groups, including land fill and outlines.

## How to get there
Sisu Nav → **Layers** button (top of the map)

## What it does
Toggle overlays; grey rows say **not yet** or **one at a time (off X first)** for mutex groups (particles, ensembles, bathy-relief).

## Before you start
On the boat's Sisu Wi-Fi/LAN with the F8 running

## What you should see
Fresh browser: AIS, weather wind and wind-discrepancy on; choices saved per browser. Overlay colours come from `sisu-nav/web/src/plugins/map/chartPalette.ts`, derived from the Poseidon export.
