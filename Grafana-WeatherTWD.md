[Home](Home) › [F8 server](F8-server) › [Grafana](Grafana-Home)

# Grafana › WeatherTWD

True wind direction and roses at anchor (19 panels) — linked from HA Weather TWD.

## How to get there
Grafana → Dashboards → **WeatherTWD** · `http://192.168.0.21:3001/d/sisu-weather-twd`

## What it does
Pick a time range; hover for values.

## Before you start
On the boat's Sisu Wi-Fi/LAN; Grafana login

## What you should see
Panels draw recent data from `Sisu_raw` (short windows) or `Sisu_1m` (≥1 h); gaps or flat lines where the NMEA feed was silent. Known issue #169: bucket `Sisu_1m` is missing, so ≥1 h views are empty.
