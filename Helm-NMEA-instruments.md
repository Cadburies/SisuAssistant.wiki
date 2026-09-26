[Home](Home) › [Home Assistant](Home-Assistant) › [Helm](Helm-Dashboard)

# Helm › NMEA instruments

Live NMEA values from the kernel (YDWG first, DataHub on failover): SOG, COG, depth, apparent wind, magnetic heading, position and fix.

## How to get there
HA → **Helm** → section **NMEA instruments (YDWG → DataHub)** · `http://192.168.0.20:8123/lovelace-helm/main`

## What it does
Display only.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Values update every few seconds; `has fix` = on; position shown in decimal degrees. If the NMEA gateway goes silent, values turn `unavailable` after 30 s instead of freezing.
