[Home](Home) › [ESPHome devices](ESPHome-devices) › [Alternator Starboard](Alternator-Starboard-Marine-Board)

# Alternator Starboard › Marine Board

Starboard alternator regulator: Marine Board (ESP32-S3) driving the alternator field, with its own web page for local control and diagnostics.

**Before you start:** On the boat's Sisu Wi-Fi/LAN (the router forwards to Sisu-IoT); device powered; Starboard Marine Board fitted and online

- [Alternator Starboard › Clear fault](Alternator-Starboard-Clear-fault) — Hard faults (stale sensor, current/voltage/temperature ceiling) latch the field off until cleared.
- [Alternator Starboard › LED, buzzer & diagnostics](Alternator-Starboard-LED-buzzer-diagnostics) — Board status LED and buzzer (with tone), runtime debug level, last reset reason and loop time.
- [Alternator Starboard › Setpoints](Alternator-Starboard-Setpoints) — User setpoints (layer 3 of the limits model): current, absorption/float/charged voltage, temperature, BMS capacity/tail/charged time, absorption max time, house current budget, RPM gate.
- [Alternator Starboard › Shadow measure-only](Alternator-Starboard-Shadow-measure-only) — Shadow mode: the board measures current, voltage and temperature but keeps the field at 0 — used during commissioning until sensors check out.
