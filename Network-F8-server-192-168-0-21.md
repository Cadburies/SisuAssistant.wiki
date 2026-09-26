[Home](Home) › [Network](Network-Vessel-networks)

# Network › F8 server (192.168.0.21)

TerraMaster F8 on Ethernet: Docker host for Signal K, Grafana, InfluxDB, MQTT Explorer, Sisu Nav and its tile server.

## How to get there
Browser on Sisu → the service ports on `192.168.0.21` · SSH `scripts/f8-ssh.sh` (port 9222, LAN only)

## What it does
Agents deploy with `scripts/f8-deploy.sh` (rsync from the Mac; the F8 has no git/apt).

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
Ports 3000 (Signal K), 3001 (Grafana), 4000 (MQTT Explorer), 8086 (InfluxDB), 8087 (tiles), 8088 (Sisu Nav) answer.
