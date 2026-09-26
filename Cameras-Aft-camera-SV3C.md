[Home](Home) › [Home Assistant](Home-Assistant) › [Cameras](Home-Assistant-Cameras)

# Cameras › Aft camera (SV3C)

SV3C PoE camera (watches the dinghy at the aft cockpit): Off / On / Sentry modes, motion → photo burst, a timed snapshot every 5 min in Sentry, reboot and clock-sync buttons.

## How to get there
HA → **Sisu** → **Cameras** (mode) or Settings → Devices → **Aft Camera** (reboot / set time) · camera `192.168.0.33`

## What it does
Choose **Mode**: Off (no stream), On (live stream), Sentry (motion → burst + timed snapshots); **Reboot** restarts the camera; **Set system date and time** syncs its clock.

## Before you start
Camera powered on the PoE switch

## What you should see
Mode shows the choice; stream live when reachable; last snapshot summary names the trigger and time. Known issue #167: in Sentry the timed snapshot records a new time even when the camera is offline.
