[Home](Home) › [Home Assistant](Home-Assistant) › [Trending](Home-Assistant-Trending)

# Trending › HA → InfluxDB

HA writes its canonical entities into InfluxDB bucket **Sisu** on the F8; Flux tasks derive `Sisu_raw` (7 days) and `Sisu_1m` (1-minute) for Grafana.

## How to get there
HA → Settings → Devices & services → **InfluxDB** (UI config entry) · data lands on `http://192.168.0.21:8086`

## What it does
None day to day; Grafana reads the buckets.

## Before you start
On the boat's Sisu Wi-Fi/LAN; F8 InfluxDB running

## What you should see
InfluxDB `/health` passes; Grafana panels show recent data. Known issue #169: bucket `Sisu_1m` is missing, so ≥1 h views are empty.
