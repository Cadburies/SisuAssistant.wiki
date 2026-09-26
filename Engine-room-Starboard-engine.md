[Home](Home) › [Home Assistant](Home-Assistant) › [Engine room](Engine-room-Dashboard)

# Engine room › Starboard engine

Starboard engine data from Signal K (N2K): alarm, RPM, coolant, oil pressure, voltages, load, fuel rate, boost and hours.

## How to get there
HA → **Engine** → section **Starboard Engine** · `http://192.168.0.20:8123/lovelace-engine/main`

## What it does
Display only.

## Before you start
Engine running and its N2K engine data reaching Signal K

## What you should see
Values while the engine runs; `unavailable` with the engine off; alarm `off` and alarms `none` normally.
