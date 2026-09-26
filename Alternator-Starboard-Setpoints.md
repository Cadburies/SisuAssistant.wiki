[Home](Home) › [ESPHome devices](ESPHome-devices) › [Alternator Starboard](Alternator-Starboard-Marine-Board)

# Alternator Starboard › Setpoints

User setpoints (layer 3 of the limits model): current, absorption/float/charged voltage, temperature, BMS capacity/tail/charged time, absorption max time, house current budget, RPM gate.

> ⚠️ Not yet verified on board.

## How to get there
`http://192.168.10.42/` → the **numbers** ending `· Starboard` (HA: Alternators › Starboard)

## What it does
Change a number → new target for the charge controller, always clamped below the fixed hard limits (250 A / 14.4 V / 125 °C) which no UI can change. ⚠️ Safety-critical.

## Before you start
On the boat's Sisu Wi-Fi/LAN (the router forwards to Sisu-IoT); device powered; Starboard Marine Board fitted and online (#11); human on board

## What you should see
Numbers show current values; a change takes effect within a control cycle and is kept across reboots.
