[Home](Home) › [Home Assistant](Home-Assistant) › [Sources](Sources-Dashboard)

# Sources › Dashboard

Which data sources are actually delivering data, in kernel priority order: NMEA gateways, boat instruments, internet fallbacks, derived values.

**Before you start:** On the boat's Sisu Wi-Fi/LAN

- [Sources › Boat instruments](Sources-Boat-instruments) — Online flags for the boat's own systems: Victron GX, Spectra, alternator boards, levels board, freezer (and freezer error).
- [Sources › Derived values note](Sources-Derived-values-note) — Explains the rule: nothing is derived while an instrument sentence is live; wind path `none` means both gateways are mute.
- [Sources › Internet fallback](Sources-Internet-fallback) — Internet sources used when the boat has no instrument for a quantity: NOAA tides, Met.no and Open-Meteo.
- [Sources › NMEA gateways](Sources-NMEA-gateways) — YDWG-02 (primary) and DataHub (failover): online, which one wind uses, data age and last error.
