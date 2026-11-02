[Home](Home) › [Home Assistant](Home-Assistant) › [Freezer](Freezer-Dashboard)

# Freezer › Temperature & setpoint

Current freezer temperature gauge and the thermostat to set the target.

## How to get there
HA → **Freezer** → section **Temperature** · `http://192.168.0.20:8123/lovelace-freezer/main`

## What it does
Drag/tap the **Setpoint** thermostat. The target is −30 °C to +20 °C in 1 °C steps, with freeze at −5 °C and fridge at 4 °C.

## Before you start
Freezer controller online

## What you should see
Temperature near the target when running; entities `unavailable` if the controller is offline.
