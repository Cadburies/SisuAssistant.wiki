[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › USB-C, Reset & Boot

USB-C (**J1** on v1.9, **J2** on v2.0) for flashing, serial logs and 5 V logic power; **Reset** and **Boot** buttons for recovery.

![Marine Board › USB-C, Reset & Boot](_img/LEDS-BUTTONS-BUZZER.png)

## How to get there
The USB-C connector (**J1** on v1.9, **J2** on v2.0) and the two push buttons

## What it does
Hold **Boot**, tap **Reset** to enter download mode; flash with ESPHome.

## What you should see
Board enumerates as a USB serial device; logs stream at boot. RGB status LED (D5): alternators blue idle / green charging / amber warning / red fault / purple shadow; levels green flash = OK, blue = HA API down; freezer cyan = compressor on. **Status LED brightness** number in HA. Schematic shown: status LEDs, Reset/Boot buttons and buzzer.
