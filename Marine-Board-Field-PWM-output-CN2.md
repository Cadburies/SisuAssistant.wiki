[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › Field PWM output (CN2)

Low-side PWM drive for the alternator field on **CN2** (+12V BAT, PWM): MCP1407 gate driver → BUK762R4-60E MOSFET, VS-43CTQ100S freewheel, fused by F3 (10 A), ~10 A continuous (copper-limited).

![Marine Board › Field PWM output (CN2)](_img/PWM-Drivers.png)

## How to get there
Connector **CN2**

## What it does
Wire the field winding between +12V BAT and PWM; add load-side fusing for inductive loads.

## What you should see
Field duty follows the controller; 0 % in Shadow.
