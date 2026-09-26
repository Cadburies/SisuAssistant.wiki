[Home](Home) › [Home Assistant](Home-Assistant) › [Sisu](Sisu-Vessel-board)

# Sisu › Live status

At-a-glance tiles: house bank, charging, combined alternator current, both alternator boards online, solar, watermaker, tank levels, genset and anchor alarm.

## How to get there
HA → **Sisu** → section **Live status** · `http://192.168.0.20:8123/lovelace/default_view`

## What it does
Display only; tap a tile for its history.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
House bank like `13.21 V (74%)` and solar in W; alternator and tank tiles read `unavailable` until the Marine Boards are on the LAN (#11, #2); Genset `off` (board not fitted).
