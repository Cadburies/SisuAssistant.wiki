[Home](Home) › [Network](Network-Vessel-networks)

# Network › HA Green (192.168.0.20)

Home Assistant Green on Ethernet: runs HA, the MQTT kernel and ESPHome; the gateway for reaching the IoT network.

## How to get there
Browser on Sisu → `http://192.168.0.20:8123` · SSH `scripts/ha-ssh.sh`

## What it does
Open HA; agents deploy config with `scripts/ha-deploy-config.sh` and check it with `scripts/ha-cli.sh core check`.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
HA login page / API answers `API running.`; SSH lands in the Green shell.
