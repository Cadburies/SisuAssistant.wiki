[Home](Home) › [Home Assistant](Home-Assistant) › [Freezer](Freezer-Dashboard)

# Freezer › All variables

List of the registered freezer entities, including the firmware cut-out.

> ⚠️ Not yet verified on board.

## How to get there
HA → **Freezer** → section **All variables** · `http://192.168.0.20:8123/lovelace-freezer/main`

## What it does
Read the list. Debug level and reset reason are not on this card until those entities are registered.

## Before you start
Freezer controller online

## What you should see
The listed rows are filled while the controller is online. The battery row is the firmware cut-out. Protection and fault code join once registers. Prefix `aft_cockpit_sisu_freezer_`.
