# Aqua Apex

**Aqua Apex** is a browser-based 3D arcade speedboat game. Race around a resort lake, hit ramps, ride water slides, collect coins, customise your boat, and explore three very different destinations through the Map Depot.

The game is delivered as a single HTML file and uses Three.js for its 3D rendering.

## Features

- **Arcade speedboat handling** with acceleration, steering, braking, boost, drifting, airtime and boat damage.
- **Ramps, stunt slides and hoops** around the main resort lake.
- **Coins and progression** for collecting rewards and buying boats.
- **Boat shop with 15 vessels**, from cheap, slow starter craft to high-performance speedboats and specialist boats.
- **Three explorable maps** connected through the warehouse-style Map Depot.
- **Animated water and lava surfaces**, boat wakes, particles, lighting and post-processing.
- **Synthesised sound effects** generated with the Web Audio API; no separate audio files are needed.
- **Keyboard and touchscreen controls**.
- **Persistent local progress** for coins, purchased boats, equipped boat and mute setting.

## The three destinations

### Main Resort Lake

The starting area is a large resort lake with shoreline scenery, obstacles, collectable coins, ramps, hoops and two water slides. A carved river route leads downstream into the Map Depot warehouse. The river can also be travelled back upstream to return to the lake.

### Map 01 — Lava Caldera

A volcanic environment built around a large open caldera.

- A downhill molten stream leads from the entrance into the open basin.
- Five volcanoes frame the caldera.
- Three named lava-tube routes: **Ember Vein**, **Obsidian Run** and **Cinder Gallery**.
- Volcanic terrain, glowing details, industrial/mining scenery and moving lava.
- The boat can roam around the basin after reaching the end of the entry stream.

### Map 02 — The Void

An original Ender-inspired arena with a boss encounter.

- Dark, purple-lit environment with floating structures, runes and glowing details.
- A flying dragon boss with an on-screen health bar.
- Four rift crystals protect the dragon.
- Destroy all four crystals before attacking the dragon.
- Fire manually aimed rift missiles from the boat. Missiles travel in a straight line; they do not automatically select or home in on targets.
- Defeating the dragon awards **7,500 coins**. Destroying a crystal also awards coins.

On desktop, firing captures the mouse so movement can be used to aim. Press **Esc** to release the pointer.

### Map 03 — Tidebreak Archipelago

A storm-lit open-ocean map designed for exploration.

- Five rocky island groups and open channels to navigate.
- A coastal lighthouse with a rotating beacon.
- Cargo freighter, partially submerged shipwreck and industrial harbour.
- Harbour crane and stacked cargo.
- Natural sea arch, navigation buoys and a swirling tidal pool.
- Scattered treasure caches that reward coins.
- A return gate leads back to the Map Depot.

## Controls

| Action | Keyboard / mouse |
|---|---|
| Accelerate | **W** or **↑** |
| Brake / reverse | **S** or **↓** |
| Steer left | **A** or **←** |
| Steer right | **D** or **→** |
| Hydro-boost | **Space** |
| Reset boat | **R** |
| Open boat shop | **B** or the on-screen Boat Shop button |
| Mute / unmute | **M** |
| Fire rift missile in The Void | **F** or **left-click** |
| Aim in The Void | Move the mouse while pointer-locked |
| Release mouse capture | **Esc** |

While airborne, use **S** to pull up for a backflip.

### Touchscreen

On touchscreen devices, use the on-screen **Left**, **Right**, **Brake**, **Boost** and **Go** controls. The Void also displays a fire button.

## Boat shop

There are **15 boats** in the catalogue. Each has its own model and handling profile, including differences in speed, acceleration, turning, grip, collision resistance, stability, hull recovery and boost.

| Boat | Price |
|---|---:|
| Starter Runabout | Free |
| Rustbucket 14 | 45 coins |
| Old Wooden Punt | 95 coins |
| Twin-Hull Catamaran | 150 coins |
| Vintage Racer 62 | 280 coins |
| Armored Hydro-Cruiser | 350 coins |
| Harbour Tug 08 | 430 coins |
| River Taxi | 560 coins |
| Apex Jet-Interceptor | 700 coins |
| Jet Dinghy S | 900 coins |
| Hydrofoil Sprint | 1,450 coins |
| Coastal Patrol 31 | 1,750 coins |
| Deepsea Explorer X | 2,100 coins |
| Twin-Turbine GT | 2,650 coins |
| Phantom XR | 3,900 coins |

Open the shop using the HUD button or **B**. Scroll the catalogue to compare the boats, then buy or equip one. The shop supports mouse-wheel, trackpad, touch and keyboard scrolling.

## Run locally

### Requirements

- A modern browser with WebGL support.
- An internet connection so the browser can load Three.js and its add-ons from the CDN.
- Python 3 (only needed for the simple local-server option below).

### Start the game

Clone the repository:

```bash
git clone https://github.com/jenitzio/AquaApex.git
cd AquaApex
```

Start a local HTTP server:

```bash
python3 -m http.server 8000
```

Open the game in your browser:

[`http://localhost:8000/AquaApex.html`](http://localhost:8000/AquaApex.html)

You can also use another local static web server or host the repository with GitHub Pages. Because the game uses JavaScript ES modules, serving it over HTTP is recommended instead of opening the HTML file directly with a `file://` URL.

There is no npm install, bundling or build step.

## Technology

- **HTML, CSS and vanilla JavaScript** for the page, interface and game logic.
- **Three.js 0.170.0**, loaded through an import map from unpkg.
- Three.js add-ons for post-processing, geometry utilities and rounded-box geometry.
- Custom GLSL shaders for animated water, lava and visual effects.
- Procedurally generated geometry, materials and canvas textures for the game world and boats.
- **Web Audio API** for synthesised engine, boost, water and gameplay sounds.
- **localStorage** for local player progress.

## Saving progress

Aqua Apex stores the following in the browser's local storage:

- Coin balance.
- Purchased boats.
- Currently equipped boat.
- Mute setting.

Progress is stored per browser and site origin. It does not automatically synchronise between different browsers or devices. Clearing the browser's site data will remove the locally saved progress.

## Troubleshooting

**The loading screen does not finish**
- Check that the browser has an internet connection; Three.js is loaded from unpkg.
- Try reloading the page.
- Run the game from a local HTTP server rather than opening the HTML file directly.

**The 3D scene does not appear**
- Check that hardware acceleration and WebGL are enabled in the browser.
- Update the browser and graphics drivers.
- Try another modern browser if the problem continues.

**Mouse aiming does not work in The Void**
- Click the game view or press **F** to fire and request pointer capture.
- Move the mouse to aim.
- Press **Esc** to release pointer capture. Browser pointer-lock permissions and behaviour can vary.

## Project structure

```text
AquaApex/
├── AquaApex.html   # Complete game: interface, rendering, maps and game logic
├── LICENSE         # Apache License 2.0
└── README.md       # Project documentation
```

## License

This project is distributed under the **Apache License 2.0**. See [LICENSE](LICENSE) for the full terms.
