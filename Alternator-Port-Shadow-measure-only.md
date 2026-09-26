[Home](Home) › [ESPHome devices](ESPHome-devices) › [Alternator Port](Alternator-Port-Marine-Board)

# Alternator Port › Shadow measure-only

Shadow mode: the board measures current, voltage and temperature but keeps the field at 0 — used during commissioning until sensors check out.

> ⚠️ Not yet verified on board.

## How to get there
`http://192.168.10.41/` → switch **Shadow measure-only · Port** (HA: Alternators › Port detail)

## What it does
ON = field forced 0 (safe); OFF = board may drive the field. ⚠️ Safety-critical: only a person aboard, after the INSTALLATION §6.4 checks.

## Before you start
On the boat's Sisu Wi-Fi/LAN (the router forwards to Sisu-IoT); device powered; Port Marine Board fitted and online (#11); human on board (safety-critical)

## What you should see
Default ON after flashing; field duty stays 0 % while ON.
