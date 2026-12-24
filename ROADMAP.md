# RailRuntime roadmap

## Now — A railroad and its roster

**I can install RailRuntime on my home server, open it in a browser, create my railroad and add my locomotives and rolling stock.** My roster is still there after the server restarts.

The [server roadmap](https://github.com/railruntime/server/blob/main/ROADMAP.md) holds the working checklist. The first demo needs no ESP32, physical layout or cloud account. [Foundation decisions](FOUNDATION.md) can proceed separately.

The host bench now exercises [device identity and ownership](adr/0003-controller-identity.md). Review the proposed model before extending pairing to multiple physical controllers.

## Next — Try a manual operating session

One possibility is to name a yard and an industry, move a hopper between them by hand, and record the move in the browser. Try it on a real layout or entirely on screen. See whether a location history, a switching list or something else would help most.

## Later — Ideas to revisit

- Turn industry demand into freight assignments and persist the results between sessions.
- Explore independent wireless locomotive control, RFID sightings and optional hub integration.
- Model routes, occupancy and dispatch, then evaluate where automation is useful.

## How the plan changes

After each working demo, use it and choose the next useful improvement. Write detailed tasks only for current work in the responsible repository. Experiments can happen whenever equipment is available. There are no release dates, version gates or required sequence for future ideas.
