[Home](Home) › [Home Assistant](Home-Assistant) › [Cameras](Home-Assistant-Cameras)

# Cameras › Forward camera (SV3C)

SV3C PoE camera (forward deck): Off / On / Sentry modes, motion → photo burst, a timed snapshot every 5 min in Sentry, reboot and clock-sync buttons. Also: IR lamp, autofocus and wiper switches.

## How to get there
HA → **Sisu** → **Cameras** (mode) or Settings → Devices → **Forward Camera** (reboot / set time) · camera `192.168.0.33` (MAC `F0:00:00:40:4E:96`, role swapped)

## What it does
Choose **Mode**: Off (no stream), On (live stream), Sentry (motion → burst + timed snapshots); **Reinit** after a power cycle reloads ONVIF and sets the clock; **Reboot** restarts the camera; **Set system date and time** syncs its clock.

## Before you start
Camera powered on the PoE switch

## What you should see
Mode shows the choice; stream live when reachable; last snapshot summary names the trigger and time. While the camera is offline the last-snapshot time does not move and notification `forward_camera_down` stays up. In Sentry that notification also stays up while the saved JPEG is under 1000 bytes. In On mode it clears when the stream entity is back. ONVIF is reloaded at most every 30 minutes until the stream is back. **Reinit** reloads ONVIF, waits until the stream is back, then sets the clock.
