[Home](Home) › [Home Assistant](Home-Assistant) › [Alternators](Alternators-Dashboard)

# Alternators › Starboard gauges & setpoints

Starboard alternator: current, house voltage and temperature gauges with coloured bands, the user setpoints under each gauge, and a detail list (enable, stage, field duty, power, fault).

> ⚠️ Not yet verified on board.

## How to get there
HA → **Alternators** → section **Starboard** · `http://192.168.0.20:8123/lovelace-alternators/overview`

## What it does
Change the number under a gauge (current, absorption/float voltage, temperature) → sends a new **user setpoint** to the Starboard board. It can only lower targets inside the fixed hard limits (250 A / 14.4 V / 125 °C), which no dashboard can change.

## Before you start
Starboard Marine Board online (#11)

## What you should see
Gauges fill with live values and band colours; setpoint numbers match the board. Board offline → gauges and numbers `unavailable`; enable/fault rows missing until the board registers them.
