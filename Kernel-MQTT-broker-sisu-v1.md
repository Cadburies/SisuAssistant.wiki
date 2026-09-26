[Home](Home) › [Home Assistant](Home-Assistant) › [Kernel](Home-Assistant-Kernel)

# Kernel › MQTT broker (sisu/v1)

HA Green's Mosquitto broker carries the `sisu/v1` kernel topics that HA, Signal K and the saloon display read.

## How to get there
HA → Settings → Add-ons → **Mosquitto broker** · broker `192.168.0.20:1883`

## What it does
None from the UI; tools subscribe to `sisu/v1/#`.

## Before you start
On the boat LAN

## What you should see
A retained kernel topic answers immediately, e.g. `sisu/v1/meta/datahub/live` → `true` while DataHub delivers.
