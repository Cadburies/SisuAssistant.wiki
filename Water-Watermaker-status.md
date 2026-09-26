[Home](Home) › [Home Assistant](Home-Assistant) › [Water](Water-Dashboard)

# Water › Watermaker status

Tiles for running, autostore countdown, flushing, alarm and product water quality (ppm).

## How to get there
HA → **Water** → first section · `http://192.168.0.20:8123/lovelace-water/main`

## What it does
Display only.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
In storage: Autostore countdown like `Autostore : 6d 10h 13m`, flush/alarm `off`, product ppm `unavailable` (only measured while making water). Known issue #165: Running reads `on` while the unit is in Autostore.
