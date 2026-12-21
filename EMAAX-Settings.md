[Home](Home) › [Home Assistant](Home-Assistant) › [EMAAX](EMAAX-Dashboard)

# EMAAX › Settings

AT3 settings view: SCM, charging profiles, BCM, and FCM/ settings side by side.

## How to get there
HA → **EMAAX** → tab **Settings** · `http://192.168.0.20:8123/lovelace-emaax/settings`

## What it does
Display only; AT3 settings are written with the `emaax` CLI, never from HA.

## Before you start
On the boat's Sisu Wi-Fi/LAN; AT3 on the Mac's USB and the bridge LaunchAgent running (`scripts/emaax-bridge-service.sh status`)

## What you should see
Updated timestamp and all SCM/BCM/FCM setting fields; the Wi-Fi password stays redacted.
