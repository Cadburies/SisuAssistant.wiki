[Home](Home) › [Sisu Nav](Sisu-Nav-App) › [Layers](Sisu-Nav-Layers)

# Sisu Nav › Layers picker

One **Map sources** sheet (Base / Overlays / Downloads) for every chart and layer action. Overlays are grouped Sea floor, Nautical chart, Weather, Traffic, Safety, Places, Reference with active counts; one-of groups switch in one click. Nautical chart carries the Poseidon detail preset and variant; Sea floor carries the source selector and pin.

## How to get there
Sisu Nav → **Layers** button (top of the map) → **Overlays**

## What it does
Toggle overlays. Grey rows say **not yet**; the old **off X first** mutex dead end is gone.

## Before you start
On the boat's Sisu Wi-Fi/LAN with the F8 running

## What you should see
Fresh browser: **Navigation** detail, AIS, weather wind and wind-discrepancy on; choices saved per browser. The Detail select has **Auto** (Overview/Coastal/Approach/Harbor by zoom) plus the manual presets; a manual choice freezes it, and editing a chart group shows **Custom**. Poseidon source/layer floors are shown in the Nautical chart section. Overlay colours come from `sisu-nav/web/src/plugins/map/chartPalette.ts`, derived from the Poseidon export.
