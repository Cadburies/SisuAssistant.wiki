[Home](Home) › [Home Assistant](Home-Assistant) › [Sisu](Sisu-Vessel-board)

# Sisu › Live status

At-a-glance tiles: house bank, charging, combined alternator current, both alternator boards online, solar, watermaker, tank levels, genset and anchor alarm, plus the battery runtime (net load W/A and time to 20% / 10% SoC).

## How to get there
HA → **Sisu** → section **Live status** · `http://192.168.0.20:8123/lovelace/default_view`

## What it does
Display only; tap a tile for its history.

## What you should see
House bank like `13.21 V (74%)` and solar in W; battery runtime shows the 10-minute mean load and `5 h 40 min (≈ 03:15)` to 20% / 10%, `Charging` while the bank takes current, `—` when idle or already below the target; alternator and tank tiles read `unavailable` until the Marine Boards are on the LAN; Genset `off` (board not fitted).
