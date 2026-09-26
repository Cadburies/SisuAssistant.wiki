[Home](Home) › [Home Assistant](Home-Assistant) › [Sisu](Sisu-Vessel-board)

# Sisu › Ship zones (shortcuts)

Button grid that jumps to every other dashboard and to the Sisu Nav chart app.

## How to get there
HA → **Sisu** → section **Ship zones** · `http://192.168.0.20:8123/lovelace/default_view`

## What it does
Tap **Engine / Alternators / Power / Water / Helm / Weather TWD / Sources** → opens that dashboard; **Sisu Nav** → opens `http://192.168.0.21:8088`; **Saloon** → opens the Water dashboard.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Each tap lands on the named dashboard; Sisu Nav opens in the browser (needs the F8 server up). Saloon's target is under review (#166).
