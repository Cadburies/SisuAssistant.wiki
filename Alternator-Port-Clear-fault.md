[Home](Home) › [ESPHome devices](ESPHome-devices) › [Alternator Port](Alternator-Port-Marine-Board)

# Alternator Port › Clear fault

Hard faults (stale sensor, current/voltage/temperature ceiling) latch the field off until cleared.

> ⚠️ Not yet verified on board.

## How to get there
`http://192.168.10.41/` → button **Clear Alternator Fault · Port** (HA: Alternators › Port detail; also an ENBL off→on cycle)

## What it does
Clears the latch; the controller restarts from zero if the cause is gone. ⚠️ Safety-critical.

## Before you start
On the boat's Sisu Wi-Fi/LAN (the router forwards to Sisu-IoT); device powered; Port Marine Board fitted and online (#11); human on board; cause of the fault understood

## What you should see
Fault-latched goes off; if the cause persists it re-latches immediately.
