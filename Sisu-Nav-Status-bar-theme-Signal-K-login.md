[Home](Home) › [Sisu Nav](Sisu-Nav-App) › [Layout](Sisu-Nav-Layout)

# Sisu Nav › Status bar, theme & Signal K login

Bottom bar: Signal K connection, position, SOG, and the ☾ Night / ☀ Day theme toggle. The boat account signs in on its own.

## How to get there
Sisu Nav (`http://192.168.0.21:8088`) → bottom of the screen

## What it does
None for a normal open. If the boat sign-in fails, enter the Signal K username and password. **☾/☀** toggles theme (saved per browser).

## Before you start
On the boat's Sisu Wi-Fi/LAN with the F8 running; `SignalKUser` and `SignalKPwd` in secrets.yaml

## What you should see
The page opens signed in, with position and SOG. The password form appears only when the boat account is rejected.
