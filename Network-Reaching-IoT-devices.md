[Home](Home) › [Network](Network-Vessel-networks)

# Network › Reaching IoT devices

ESP32 devices live on Sisu-IoT; people on Sisu reach their web pages through the router, agents reach them from the HA Green shell.

## How to get there
People: browser on Sisu → `http://192.168.10.4x/` · agents: `scripts/ha-ssh.sh` then `curl http://192.168.10.4x/`

## What it does
Open a device's own web page (ESPHome web_server; Marine Boards ask for user `sisu` / `marine_board_web_password`,) or its OTA/API from HA.

## Before you start
On the boat's Sisu Wi-Fi/LAN; device powered and on Sisu-IoT

## What you should see
The device's page answers (e.g. saloon display `.45`); boards not yet fitted do not answer.
