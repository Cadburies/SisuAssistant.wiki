[Home](Home) › [Home Assistant](Home-Assistant) › [Cameras](Home-Assistant-Cameras)

# Cameras › Forward camera (SV3C)

SV3C PoE camera (forward deck): Off / On / Sentry modes, motion → photo burst, a timed snapshot every 5 min in Sentry, reboot and clock-sync buttons. Also: IR lamp, autofocus and wiper switches.

## How to get there
HA → **Sisu** → **Cameras** (mode) or Settings → Devices → **Forward Camera** (reboot / set time) · camera `192.168.0.34`

## What it does
Choose **Mode**: Off (no stream), On (live stream), Sentry (motion → burst + timed snapshots); **Reboot** restarts the camera; **Set system date and time** syncs its clock.

## Before you start
Camera powered on the PoE switch

## What you should see
Mode shows the choice; stream live when reachable; last snapshot summary names the trigger and time. Known issue #167: in Sentry the timed snapshot records a new time even when the camera is offline.
