[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › USB-C, Reset & Boot

USB-C (**J1**) for flashing, serial logs and 5 V logic power; **Reset** and **Boot** buttons for recovery.

![Marine Board › USB-C, Reset & Boot](_img/LEDS-BUTTONS-BUZZER.png)

## How to get there
Connector **J1** and the two push buttons

## What it does
Hold **Boot**, tap **Reset** to enter download mode; flash with ESPHome.

## What you should see
Board enumerates as a USB serial device; logs stream at boot. Schematic shown: status LEDs (v1.9: RGB WS2812B D5 on GPIO1), Reset/Boot buttons and buzzer.
