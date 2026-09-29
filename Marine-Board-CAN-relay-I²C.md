[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › CAN, relay & I²C

NMEA 2000 CAN on **U7** (termination jumper **JP1**), SPDT relay contacts on **U12** (common fused by F4 10 A), and a Qwiic-style I²C port **CN3**.

![Marine Board › CAN, relay & I²C](_img/CAN-INTERFACE.png)

![Marine Board › CAN, relay & I²C](_img/OUTPUT-RELAY.png)

## How to get there
Connectors **U7** (CAN), **U12** (relay NC/CO/NO), **CN3** (I²C)

## What it does
Fit JP1 only if the board ends the CAN backbone; relay switched by firmware.

## What you should see
CAN traffic visible in Signal K when wired; relay clicks on command.
