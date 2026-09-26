[Home](Home) › [Home Assistant](Home-Assistant) › [Sources](Sources-Dashboard)

# Sources › Boat instruments

Online flags for the boat's own systems: Victron GX, Spectra, alternator boards, levels board, freezer (and freezer error).

## How to get there
HA → **Sources** → section **3 · Boat instruments** · `http://192.168.0.20:8123/lovelace-sources/main`

## What it does
Display only.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
`on` = data flowing; Alternators and Levels `off` until those Marine Boards are fitted (#11, #2). Known issue #164: Freezer shows online even when the controller is offline.
