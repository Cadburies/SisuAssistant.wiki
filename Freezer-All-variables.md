[Home](Home) › [Home Assistant](Home-Assistant) › [Freezer](Freezer-Dashboard)

# Freezer › All variables

Full list of every freezer entity, including controller diagnostics (debug level, reset reason).

> ❌ Known broken — see the issue tracker.

## How to get there
HA → **Freezer** → section **All variables** · `http://192.168.0.20:8123/lovelace-freezer/main`

## What it does
Change **Debug level** → sets the controller's log verbosity (0–3).

## Before you start
Freezer controller online

## What you should see
Every row filled while the controller is online. Currently broken: the diagnostics rows point at `select.freezer_debug_level` / `text_sensor.freezer_reset_reason`, which HA does not have (text sensors appear as `sensor.*`, and the device's entities carry the `aft_cockpit_sisu_freezer_` prefix). Tracked in #163.
