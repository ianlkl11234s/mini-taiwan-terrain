# Mini Taiwan Terrain

**Taiwan's mountains as a 3D paper map you can fly over.**

Real elevation data, drawn like an old printed topographic map. Fly between peaks, walk on the ground, or add rivers, railways and a typhoon.
It runs in your browser. It is free, and you don't need to sign up.

### [▶ Open the map](https://mini-taiwan-terrain.itsmigu.com/)

It works best on a computer.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/mini-taiwan-terrain/issues)

[![The peaks around Yushan, with contour lines and height colors](docs/screenshots/yushan.jpg)](https://mini-taiwan-terrain.itsmigu.com/)

## What you can do

- **Jump to a place**: pick one of eight places, such as Yushan, or enter coordinates.
- **Meet the peaks**: select a name to fly there and see its height.
- **Take a tour**: let the camera fly between two points, circle a peak or follow a contour line.
- **Walk**: explore the ground in first person with the W, A, S and D keys.
- **Add layers**: choose from more than 20, such as rivers, reservoirs, railways, airports, power towers and hospitals.
- **Watch trains**: see Taiwan Railway and high-speed trains move by timetable, and change the time.
- **Change the look**: adjust contour lines, light, weather and paper texture, or switch on a typhoon.

![Nanhua Reservoir with its water level shown as 90%](docs/screenshots/nanhua-reservoir.jpg)

*Nanhua Reservoir. The label shows how full it was when we took the picture.*

## Before you use it

- **Terrain detail is limited.** The elevation data has one point every 20 meters, so small cliffs and paths don't appear.
- **Train positions are estimates.** They come from timetables and don't show delays.
- **The typhoon is an effect.** It is not a forecast or a real storm.
- **Some peaks are missing.** The list doesn't cover every mountain in Taiwan.

Don't use this map for hiking or navigation.

## Where the data comes from

| Data | Source |
|---|---|
| Elevation | National Land Surveying and Mapping Center, 20 m terrain model (2024) |
| Coastlines around Taiwan | Natural Earth |
| Reservoirs, trains and other layers | Collected for [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse) |

## How it works

- **Heights are stored as colors.** Each map tile is a PNG picture, and the red, green and blue values of a pixel add up to a height in meters. The browser turns them back into terrain. See [`dem.js`](src/engine/dem.js).
- **Terrain loads in two rings.** Near you it is detailed, and farther away it is coarser. At most two pieces are built per frame, within about 12 milliseconds, so dragging stays smooth. See [`chunks.js`](src/engine/chunks.js).
- **Rivers come from the terrain itself.** A script lets water run downhill across about 260 million grid cells and counts how much passes through each one. Those counts draw the "River Sim" layer. See [`bake_flow_accum.py`](scripts/bake_flow_accum.py).
- **The typhoon is all math.** It uses no images or weather data. One formula shapes both the cloud surface and its texture, so the eye, the eyewall and the rain bands always line up. See [`typhoon.js`](src/engine/typhoon.js).
- **It rests when you do.** When nothing moves, the map draws one sharp frame and stops, which saves battery. See [`index.js`](src/engine/index.js).

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or later. Terrain files are not in this repository, so tell the site to read ours:

```bash
git clone --depth 1 https://github.com/ianlkl11234s/mini-taiwan-terrain.git
cd mini-taiwan-terrain
npm ci
VITE_TILE_BASE=https://tiles.itsmigu.com npm run dev
```

Then open <http://localhost:5173>. Live reservoir levels need a database that we don't share.

Built with React, Vite and Three.js. For layers, data scripts and deployment, see the [technical guide](docs/TECHNICAL.md) (in Chinese).

## Thanks and license

This project started from [monolith-terrain](https://github.com/kaolti/monolith-terrain) by kaolti. We added Taiwan's terrain, peaks, map layers and the typhoon.

The code uses the [MIT License](LICENSE), which keeps the original author's copyright. The data follows each source's own terms.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
