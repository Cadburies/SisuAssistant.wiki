[Home](Home) › [Home Assistant](Home-Assistant) › [Freezer](Freezer-Dashboard)

# Freezer › All variables

Full list of every freezer entity, including controller diagnostics (debug level, reset reason).

> ⚠️ Not yet verified on board.

## How to get there
HA → **Freezer** → section **All variables** · `http://192.168.0.20:8123/lovelace-freezer/main`

## What it does
Change **Debug level** → sets the controller's log verbosity (0–3).

## Before you start
Freezer controller online

## What you should see
Every row filled while the controller is online, including debug level and reset reason. Prefix `aft_cockpit_sisu_freezer_` matches the live device (area Aft Cockpit + Sisu Freezer). Debug and reset register once that controller is online.
