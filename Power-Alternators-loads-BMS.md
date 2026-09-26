[Home](Home) › [Home Assistant](Home-Assistant) › [Power](Power-Dashboard)

# Power › Alternators, loads & BMS

Lists for combined alternator output, AC/DC loads (grid, inverter, AC, DC) and BMS details incl. min/max cell voltage.

## How to get there
HA → **Power** → section **Alternators & loads** · `http://192.168.0.20:8123/lovelace-power/system`

## What it does
Display only.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Inverter/AC load in W; grid `0 W` off shore power; alternator rows `unavailable` while the boards are offline; cell min/max may read `unavailable` if the BMS does not publish them.
