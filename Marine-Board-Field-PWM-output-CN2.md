[Home](Home) › [Marine Board hardware](Marine-Board-hardware) › [Marine Board](Marine-Board-Overview)

# Marine Board › Field PWM output (CN2)

Low-side PWM drive for the alternator field on **CN2** (+12V BAT, PWM1): MCP1407 gate driver → BUK762R4-60E MOSFET, VS-43CTQ100S freewheel, fused by F3 (15 A class), ~10 A continuous (copper-limited).

## How to get there
Connector **CN2**

## What it does
Wire the field winding between +12V BAT and PWM1; add load-side fusing for inductive loads.

## Before you start
Physical access to the board; power off before wiring

## What you should see
Field duty follows the controller; 0 % in Shadow.
