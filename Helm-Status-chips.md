[Home](Home) › [Home Assistant](Home-Assistant) › [Helm](Helm-Dashboard)

# Helm › Status chips

Top chips: active NMEA source, YDWG/DataHub health, anchor alarm and GPS-lost, distance from the drop point, house voltage and charging.

## How to get there
HA → **Helm** → first section · `http://192.168.0.20:8123/lovelace-helm/main`

## What it does
Display only; tap a chip for its history.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
NMEA source names the gateway in use; anchor chips `off` when not anchored; distance `unavailable` until an anchor drop is set.
