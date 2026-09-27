[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › Overview

Sisu Marine Board: ESP32-S3 controller with 12 V input, field PWM output, relay, CAN, isolated inputs, two 4–20 mA loops, shunt monitor and USB-C.

![Marine Board › Overview](_img/ESP32-new.png)

**Before you start:** Physical access to the board; power off before wiring

- [Marine Board › Power input (CN1)](Marine-Board-Power-input-CN1) — 12 V battery in on **CN1** (GND, +12V BAT) through reverse diode, fuse F1, SMBJ18A TVS and filter; USB-C powers logic/programming only.
- [Marine Board › Field PWM output (CN2)](Marine-Board-Field-PWM-output-CN2) — Low-side PWM drive for the alternator field on **CN2** (+12V BAT, PWM1): MCP1407 gate driver → BUK762R4-60E MOSFET, VS-43CTQ100S freewheel, fused by F3 (15 A class), ~10 A continuous (copper-limited).
- [Marine Board › Isolated inputs (U13)](Marine-Board-Isolated-inputs-U13) — Opto-isolated **ENBL** and **RPM** inputs and the **TMP1** 1-Wire temperature probe on connector **U13**.
- [Marine Board › Tank loops & battery shunt](Marine-Board-Tank-loops-battery-shunt) — Two 12 V 4–20 mA tank-sender loops (**U5** LVL1, **U6** LVL2) and a Kelvin sense input for a 400 A / 75 mV battery shunt (**U4** SH−/SH+).
- [Marine Board › CAN, relay & I²C](Marine-Board-CAN-relay-I²C) — NMEA 2000 CAN on **U7** (termination jumper **JP1**), SPDT relay contacts on **U12**, and a Qwiic-style I²C port **CN3**.
- [Marine Board › Display connector & GPIO headers](Marine-Board-Display-connector-GPIO-headers) — Connector **J2** for a 4.0" 480×480 QSPI touch display (FSPI bus, backlight, I²C touch), plus two 2-pin headers **H6** (GPIO39, GPIO16) and **H7** (GPIO5, GPIO6) for spare I/O.
- [Marine Board › USB-C, Reset & Boot](Marine-Board-USB-C-Reset-Boot) — USB-C (**J1**) for flashing, serial logs and 5 V logic power; **Reset** and **Boot** buttons for recovery.
