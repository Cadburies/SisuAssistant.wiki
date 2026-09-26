[Home](Home) › [Home Assistant](Home-Assistant) › [Freezer](Freezer-Dashboard)

# Freezer › Power & status

Local battery voltage, compressor state, battery-low and probe-fail flags, and whether the controller is online.

## How to get there
HA → **Freezer** → section **Power & status** · `http://192.168.0.20:8123/lovelace-freezer/main`

## What it does
Display only.

## Before you start
Freezer controller online

## What you should see
Battery ~12–13 V, compressor cycling on/off, alarms `off`, Online `on`. Known issue #164: Online can read `on` while the controller is offline.
