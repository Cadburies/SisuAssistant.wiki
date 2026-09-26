[Home](Home) › [ESPHome devices](ESPHome-devices) › [Alternator Starboard](Alternator-Starboard-Marine-Board)

# Alternator Starboard › Clear fault

Hard faults (stale sensor, current/voltage/temperature ceiling) latch the field off until cleared.

> ⚠️ Not yet verified on board.

## How to get there
`http://192.168.10.42/` → button **Clear Alternator Fault · Starboard** (HA: Alternators › Starboard detail; also an ENBL off→on cycle)

## What it does
Clears the latch; the controller restarts from zero if the cause is gone. ⚠️ Safety-critical.

## Before you start
On the boat's Sisu Wi-Fi/LAN (the router forwards to Sisu-IoT); device powered; Starboard Marine Board fitted and online (#11); human on board; cause of the fault understood

## What you should see
Fault-latched goes off; if the cause persists it re-latches immediately.
