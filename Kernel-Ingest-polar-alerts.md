[Home](Home) › [Home Assistant](Home-Assistant) › [Kernel](Home-Assistant-Kernel)

# Kernel › Ingest & polar alerts

Alerts when both NMEA gateways go silent (and clears on recovery), and when engine RPM is unknown so polar logging pauses.

## How to get there
HA → Settings → Automations → `Sisu · NMEA Ingest …` / `Sisu · Engine RPM …` · `http://192.168.0.20:8123/config/automation/dashboard`

## What it does
Fire automatically; notifications appear in HA and on phones.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
No active alert in normal operation; each `…Down/Unknown` alert is followed by its `…Recovered` clear.
