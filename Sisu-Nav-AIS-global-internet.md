[Home](Home) › [Sisu Nav](Sisu-Nav-App) › [Ais](Sisu-Nav-Ais)

# Sisu Nav › AIS (global, internet)

Internet AIS (AISStream.io) beyond VHF range — violet dots, separate from the boat's own AIS layer. Not for collision avoidance.

> ❌ Known broken — see the issue tracker.

## How to get there
Sisu Nav → **Layers** (top of map) → **AIS (global, internet)**

## What it does
Toggle; click a dot for MMSI/name/SOG.

## Before you start
On the boat's Sisu Wi-Fi/LAN with the F8 running; internet for forecast/online layers; `AISSTREAM_API_KEY` configured

## What you should see
Violet dots in the view on a ~1 min poll. Currently the feed reports `connected: false` (WebSocket error) — see #170.
