[Home](Home) › [Sisu Nav](Sisu-Nav-App) › [Charts](Sisu-Nav-Charts)

# Sisu Nav › Offline harvest

Download tiles of the current view for offline use: provider, tile-count estimate, **Start**, and a resumable Jobs list.

> ⚠️ Not yet verified on board.

## How to get there
Sisu Nav → **Charts** → pick a harvest provider → **Start**

## What it does
**Start** queues a job; **Resume** continues an interrupted one; paid providers ask for a key (**Save on server**).

## Before you start
On the boat's Sisu Wi-Fi/LAN with the F8 running; internet for forecast/online layers

## What you should see
Jobs list shows progress and `filled N`; `filled 0 — none landed` if nothing arrived. Status unverified until #137 (EACCES on /data/tiles) closes.
