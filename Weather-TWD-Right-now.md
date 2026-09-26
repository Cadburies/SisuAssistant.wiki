[Home](Home) › [Home Assistant](Home-Assistant) › [Weather TWD](Weather-TWD-Dashboard)

# Weather TWD › Right now

Apparent and true wind speed, 6 h max TWS, true wind direction and a compass rose showing TWD.

## How to get there
HA → **Weather TWD** → section **Right now** · `http://192.168.0.20:8123/lovelace-weather-anchor/main`

## What it does
Display only.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Speeds in kn and TWD in ° with the compass needle matching; TWS max (6h) can read `unknown` shortly after an HA restart. Known issue #162: with YDWG down, wind values freeze at the last YDWG value.
