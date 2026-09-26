[Home](Home) › [Third-party devices](Third-party-devices)

# YDWG-02 NMEA gateway

Yacht Devices YDWG-02: the primary NMEA 2000 → NMEA 0183 source for the kernel and Signal K.

## How to get there
Device at `192.168.10.30` (NMEA TCP port 1456; own web UI on port 80)

## What it does
None day to day; configure via its web UI.

## Before you start
On the boat LAN; N2K backbone powered

## What you should see
TCP 1456 accepts connections and streams sentences. It can accept TCP yet send no NMEA (seen 2026-09-25/26, #162) — the kernel then treats it as mute and HA values go `unavailable`.
