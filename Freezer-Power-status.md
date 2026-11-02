[Home](Home) › [Home Assistant](Home-Assistant) › [Freezer](Freezer-Dashboard)

# Freezer › Power & status

Local battery voltage, compressor state, firmware cut-out, probe fail, and whether the controller is online.

## How to get there
HA → **Freezer** → section **Power & status** · `http://192.168.0.20:8123/lovelace-freezer/main`

## What it does
Display only.

## Before you start
Freezer controller online

## What you should see
Battery ~12–13 V, compressor cycling, firmware cut-out and probe fail `off`, Online `on`. Online `off` when the controller is not reachable. The cut-out follows Low, Med, or High once is flashed.
