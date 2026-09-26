[Home](Home) › [ESPHome devices](ESPHome-devices) › [Alternator Port](Alternator-Port-Marine-Board)

# Alternator Port › Marine Board

Port alternator regulator: Marine Board (ESP32-S3) driving the alternator field, with its own web page for local control and diagnostics.

**Before you start:** On the boat's Sisu Wi-Fi/LAN (the router forwards to Sisu-IoT); device powered; Port Marine Board fitted and online

- [Alternator Port › Clear fault](Alternator-Port-Clear-fault) — Hard faults (stale sensor, current/voltage/temperature ceiling) latch the field off until cleared.
- [Alternator Port › LED, buzzer & diagnostics](Alternator-Port-LED-buzzer-diagnostics) — Board status LED and buzzer (with tone), runtime debug level, last reset reason and loop time.
- [Alternator Port › Setpoints](Alternator-Port-Setpoints) — User setpoints (layer 3 of the limits model): current, absorption/float/charged voltage, temperature, BMS capacity/tail/charged time, absorption max time, house current budget, RPM gate.
- [Alternator Port › Shadow measure-only](Alternator-Port-Shadow-measure-only) — Shadow mode: the board measures current, voltage and temperature but keeps the field at 0 — used during commissioning until sensors check out.
- [Alternator › Shadow commissioning (flow)](Alternator-Shadow-commissioning-flow) — The order to bring a new alternator board into service: flash, Shadow ON, verify current/voltage/temperature against reference, then Shadow OFF.
