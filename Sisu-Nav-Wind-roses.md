[Home](Home) › [Sisu Nav](Sisu-Nav-App) › [Roses](Sisu-Nav-Roses)

# Sisu Nav › Wind roses

Historical wind roses from this boat's own logged wind (InfluxDB `Sisu_1m`), plus an opt-in community map.

> ❌ Known broken — see the issue tracker.

## How to get there
Sisu Nav → **Layers** (top of map) → **Wind roses** → **Roses** panel

## What it does
Pick last N days / N months / month-of-year; click a rose cell for samples; **Share** opts in to the community map.

## Before you start
On the boat's Sisu Wi-Fi/LAN with the F8 running

## What you should see
Roses per map cell. Currently broken: the API returns 502 because InfluxDB bucket `Sisu_1m` does not exist (#169).
