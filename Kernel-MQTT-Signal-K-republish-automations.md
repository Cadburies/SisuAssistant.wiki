[Home](Home) › [Home Assistant](Home-Assistant) › [Kernel](Home-Assistant-Kernel)

# Kernel › MQTT/Signal K republish automations

Automations that republish alternator and house-voltage values to MQTT/Signal K and send the 1 h AWS trend to the saloon display.

## How to get there
HA → Settings → Automations → names starting `Sisu ·` · `http://192.168.0.20:8123/config/automation/dashboard`

## What it does
Each can be disabled/enabled or run manually from its menu.

## Before you start
On the boat's Sisu Wi-Fi/LAN

## What you should see
All `on`; the AWS trend fires every few minutes; alternator republish only fires while the boards send data.
