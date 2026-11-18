[Home](Home) › [Third-party devices](Third-party-devices)

# SV3C PoE cameras (device)

Two SV3C PoE cameras (forward `.33`, aft `.34`) controlled by HA over ONVIF. Roles swapped 2026-10-04: forward is MAC `F0:00:00:40:4E:96`, aft is MAC `F0:00:00:41:BC:CE`.

> ⚠️ Not yet verified on board.

## How to get there
Device web UIs `http://192.168.0.33/` (forward) and `http://192.168.0.34/` (aft)

## What it does
Camera settings on the device; modes from HA (Cameras).

## Before you start
On the boat LAN; PoE switch powered

## What you should see
Web UI and ONVIF answer when the camera is powered. On 2026-11-17 neither unit answered ARP. Aft's last real JPEG was 2026-10-24 03:52. Forward has had no snapshot since 2026-08-15.
