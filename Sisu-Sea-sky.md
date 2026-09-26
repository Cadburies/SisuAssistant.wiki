[Home](Home) › [Home Assistant](Home-Assistant) › [Sisu](Sisu-Vessel-board)

# Sisu › Sea & sky

Tiles for depth, nearest tide station and next high/low tide, air and water temperature, apparent wind (now and 6 h max), sun and moon rise/set.

## How to get there
HA → **Sisu** → section **Sea & sky** · `http://192.168.0.20:8123/lovelace/default_view`

## What it does
Display only; tap a tile for its history.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Live depth and wind from the NMEA gateway; tide times read like `14:45 (in 4h 13m)`; AWS max (6h) can show `unknown` shortly after an HA restart. If the NMEA gateway goes silent, these tiles turn `unavailable` after 30 s instead of freezing.
