[Home](Home) › [Home Assistant](Home-Assistant) › [Kernel](Home-Assistant-Kernel)

# Home Assistant › Kernel

- [Kernel › Ingest & polar alerts](Kernel-Ingest-polar-alerts) — Alerts when both NMEA gateways go silent (and clears on recovery), and when engine RPM is unknown so polar logging pauses.
- [Kernel › MQTT broker (sisu/v1)](Kernel-MQTT-broker-sisu-v1) — HA Green's Mosquitto broker carries the `sisu/v1` kernel topics that HA, Signal K and the saloon display read.
- [Kernel › MQTT/Signal K republish automations](Kernel-MQTT-Signal-K-republish-automations) — Automations that republish alternator and house-voltage values to MQTT/Signal K and send the 1 h AWS trend to the saloon display.
- [Kernel › NMEA ingest add-on](Kernel-NMEA-ingest-add-on) — Local Supervisor add-on that listens to YDWG and DataHub at the same time and publishes the best value per quantity to `sisu/v1`.
