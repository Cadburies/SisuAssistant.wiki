[Home](Home) › [Home Assistant](Home-Assistant) › [Helm](Home-Assistant-Helm)

# Helm › Route (ETA & waypoints)

Active Signal K route at a glance: status tile plus ETA, time to go, distance remaining, next waypoint, its distance and ETA.

## How to get there
HA → sidebar **Helm** → grid **Route** (2nd grid, under the status chips) · `http://192.168.0.20:8123/lovelace-helm/main`

## What it does
Display only — no tap/hold actions.

## Before you start
On the boat's Sisu Wi-Fi/LAN; a route activated in Signal K (Freeboard, KIP or Sisu Nav › Route)

## What you should see
*Active route* shows the route name; values refresh each poll. No route → *Active route* = `No active route`, the six sensors `unavailable`.
