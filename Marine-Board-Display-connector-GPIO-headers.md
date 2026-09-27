[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › Display connector & GPIO headers

Connector **J2** for a 4.0" 480×480 QSPI touch display (FSPI bus, backlight, I²C touch), plus two 2-pin headers **H6** (GPIO39, GPIO16) and **H7** (GPIO5, GPIO6) for spare I/O.

![Marine Board › Display connector & GPIO headers](_img/FSPI-new.png)

## How to get there
Board edge: **J2** FPC connector (18-pin display) and the two 2-pin male headers **H6**, **H7**

## What it does
Plug in the display's FPC (contacts per the connector orientation) or jumper spare GPIOs from H6/H7.

## Before you start
Physical access to the board; power off before plugging the FPC

## What you should see
Display powers from +3.3 V with backlight on GPIO18 and touch on the shared I²C bus once firmware drives it; H6/H7 pins are plain 3.3 V GPIO.
