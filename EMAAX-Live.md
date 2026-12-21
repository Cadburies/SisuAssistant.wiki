[Home](Home) › [Home Assistant](Home-Assistant) › [EMAAX](EMAAX-Dashboard)

# EMAAX › Live

Live AT3 view: battery/regulator top values, engines and side by side, and raw diagnostics.

## How to get there
HA → **EMAAX** → top tab **Live** · `http://192.168.0.20:8123/lovelace-emaax/main`

## What it does
Display only, plus 24 h history graphs for battery and engine RPM.

## Before you start
On the boat's Sisu Wi-Fi/LAN; AT3 on the Mac's USB and the bridge LaunchAgent running (`scripts/emaax-bridge-service.sh status`)

## What you should see
Heading `E-MAAX AT3` with the app's critical/warning banner and, while charging, time to charge; top values and warnings, Engine / Engine side by side, BCM/SCM values and raw diagnostics below.
