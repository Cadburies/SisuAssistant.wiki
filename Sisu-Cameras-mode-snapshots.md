[Home](Home) › [Home Assistant](Home-Assistant) › [Sisu](Sisu-Vessel-board)

# Sisu › Cameras (mode & snapshots)

Aft and forward camera columns: mode selector (Off / On / Sentry), live stream when on, motion flag and last snapshot with its summary.

## How to get there
HA → **Sisu** → section **Cameras** · `http://192.168.0.20:8123/lovelace/default_view`

## What it does
Tap **Camera Mode** → choose Off, On or Sentry (Sentry: motion triggers a photo burst). Stream and snapshot panels only appear when the mode allows.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Mode shows the current choice; last snapshot info like `Timed · 2026-09-26 10:30:00` or `No snapshot yet`; stream tile blank/unavailable when the camera is off the network.
