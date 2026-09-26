[Home](Home) › [Home Assistant](Home-Assistant) › [Power](Power-Dashboard)

# Power › Solar (3× MPPT)

Per-array solar power (roof forward, roof mid, aft), total, today's yield and charger state.

## How to get there
HA → **Power** → section **Solar (3× MPPT)** · `http://192.168.0.20:8123/lovelace-power/system`

## What it does
Display only.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Watts per array summing to the total; yield in kWh growing through the day; state `bulk`/`absorption`/`float` by day, `off` at night.
