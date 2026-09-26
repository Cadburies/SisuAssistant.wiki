[Home](Home) › [F8 server](F8-server) › [Grafana](Grafana-Home)

# Grafana › Power & Charging

House bank, solar and alternator charging trends (20 panels).

## How to get there
Grafana → Dashboards → **Power & Charging** · `http://192.168.0.21:3001/d/sisu-power-charging`

## What it does
Pick a time range; hover for values.

## Before you start
On the boat's Sisu Wi-Fi/LAN; Grafana login

## What you should see
Panels draw recent data from `Sisu_raw` (short windows) or `Sisu_1m` (≥1 h); gaps or flat lines where the NMEA feed was silent. Known issue #169: bucket `Sisu_1m` is missing, so ≥1 h views are empty.
