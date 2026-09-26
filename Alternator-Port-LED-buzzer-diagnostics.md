[Home](Home) › [ESPHome devices](ESPHome-devices) › [Alternator Port](Alternator-Port-Marine-Board)

# Alternator Port › LED, buzzer & diagnostics

Board status LED and buzzer (with tone), runtime debug level, last reset reason and loop time.

> ⚠️ Not yet verified on board.

## How to get there
`http://192.168.10.41/` → **Status LED**, **Buzzer**, **Buzzer tone Hz**, **Debug level**

## What it does
Toggle LED/buzzer (test), set tone, set log level 0–3; no effect on charging.

## Before you start
On the boat's Sisu Wi-Fi/LAN (the router forwards to Sisu-IoT); device powered; Port Marine Board fitted and online (#11)

## What you should see
LED/buzzer respond immediately; reset reason names the last boot cause.
