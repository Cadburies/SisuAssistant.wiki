[Home](Home) › [Third-party devices](Third-party-devices)

# Victron Color Control / GX

Victron GX: battery, BMS, solar chargers and inverter data via its MQTT broker; the BMS remains charge authority.

> ⚠️ Not yet verified on board.

## How to get there
Device at `192.168.10.32` (MQTT 1883; VRM/Remote Console on the GX)

## What it does
None from HA except reading; settings on the GX itself.

## Before you start
On the boat LAN; GX powered

## What you should see
MQTT 1883 answers and HA's Victron source is on. Observed offline from ~14:40 UTC 2026-09-26 (#172).
