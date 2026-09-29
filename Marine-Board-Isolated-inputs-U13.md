[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › Isolated inputs (U13)

Opto-isolated **ENBL** and **RPM** inputs and the **TMP1** 1-Wire temperature probe on connector **U13**.

![Marine Board › Isolated inputs (U13)](_img/RPM.png)

## How to get there
Connector **U13** (ENBL, RPM, TMP1)

## What it does
ENBL = enable signal (off→on also clears a latched fault); RPM from an alternator phase (stator) lead, before the bridge rectifier; TMP1 = DS18B20 probe.

## What you should see
ENBL/RPM show in HA/web page; temperature reads within a second of boot. Schematic shown: the RPM input (C39 coupling, divider, PC817, Schmitt buffer).
