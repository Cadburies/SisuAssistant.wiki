[Home](Home) › [Home Assistant](Home-Assistant) › [Helm](Helm-Dashboard)

# Helm › Route (ETA & waypoints)

Active Signal K route at a glance: status tile plus ETA, time to go, distance remaining, next waypoint, its distance and ETA.

## How to get there
HA → sidebar **Helm** → grid **Route** (2nd grid, under the status chips) · `http://192.168.0.20:8123/lovelace-helm/main`

## What it does
Display only — no tap/hold actions.

## Before you start
Also: a route activated in Signal K (Freeboard, KIP or Sisu Nav › Route)

## What you should see
*Active route* shows the route name. ETA is a local date and time. Time to go is `D:HH:MM:SS`, or `H:MM:SS` under a day, or `M:SS` under an hour. No route → *Active route* = `No active route`, the six sensors `unavailable`.
