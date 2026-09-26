[Home](Home) › [Home Assistant](Home-Assistant) › [Kernel](Home-Assistant-Kernel)

# Kernel › NMEA ingest add-on

Local Supervisor add-on that listens to YDWG and DataHub at the same time and publishes the best value per quantity to `sisu/v1`.

## How to get there
HA → Settings → Add-ons → **Sisu NMEA ingest** (slug `local_sisu_nmea_ingest`)

## What it does
**Start / Restart / Rebuild** on the add-on page; the update entity offers new versions.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Add-on running; Sources dashboard shows fresh ages; the update entity reads `off` when current.
