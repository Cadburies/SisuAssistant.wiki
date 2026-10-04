[Home](Home)

# Third-party devices

- [DataHub NMEA gateway (failover)](DataHub-NMEA-gateway-failover) — Second NMEA gateway used when YDWG is silent (currently supplies position and SOG).
- [SV3C PoE cameras (device)](SV3C-PoE-cameras-device) — Two SV3C PoE cameras (forward `.33`, aft `.34`) controlled by HA over ONVIF. Roles swapped 2026-10-04: forward is MAC `F0:00:00:40:4E:96`, aft is MAC `F0:00:00:41:BC:CE`.
- [Spectra Newport 400c watermaker](Spectra-Newport-400c-watermaker) — Spectra watermaker controller on the LAN; HA drives it through its WebSocket UI.
- [Veratron OL43 helm display (planned)](Veratron-OL43-helm-display-planned) — Planned N2K helm gauge display; primary navigation data stays on N2K.
- [Victron Color Control / GX](Victron-Color-Control-GX) — Victron GX: battery, BMS, solar chargers and inverter data via its MQTT broker; the BMS remains charge authority.
- [YDWG-02 NMEA gateway](YDWG-02-NMEA-gateway) — Yacht Devices YDWG-02: the primary NMEA 2000 → NMEA 0183 source for the kernel and Signal K.
