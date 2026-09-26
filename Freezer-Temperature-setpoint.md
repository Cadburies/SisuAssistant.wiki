[Home](Home) › [Home Assistant](Home-Assistant) › [Freezer](Freezer-Dashboard)

# Freezer › Temperature & setpoint

Current freezer temperature gauge and the thermostat to set the target.

## How to get there
HA → **Freezer** → section **Temperature** · `http://192.168.0.20:8123/lovelace-freezer/main`

## What it does
Drag/tap the **Setpoint** thermostat → changes the target temperature on the freezer controller.

## Before you start
Freezer controller online

## What you should see
Temperature well below 0 °C and near the target when running; entities `unavailable` if the controller is offline.
