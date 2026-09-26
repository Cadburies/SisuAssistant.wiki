[Home](Home) › [Home Assistant](Home-Assistant) › [Sources](Sources-Dashboard)

# Sources › NMEA gateways

YDWG-02 (primary) and DataHub (failover): online, which one wind uses, data age and last error.

## How to get there
HA → **Sources** → section **1 · NMEA** · `http://192.168.0.20:8123/lovelace-sources/main`

## What it does
Display only.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Healthy: age a few seconds, error empty. A dead gateway shows a large age and an error like `No route to host`; Wind using should then name the other gateway. Wind using switches to the other gateway, or `none` when neither delivers fresh wind.
