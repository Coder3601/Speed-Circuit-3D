# Block Racer 3D

Block Racer 3D is a browser-based 3D driving, flying, sailing, train, on-foot, combat, and career simulation built with Three.js and plain HTML/CSS/JavaScript.

The current main implementation is [`v8.html`](v8.html).

## Highlights

- Grand Prix circuit racing, free-play exploration, war missions, and career jobs
- A continuously generated open world with hundreds of connected biome chunks
- Land, sea, air, military, rescue, and space vehicles
- Live day/night and season cycles, dynamic weather, clouds, storms, fog, rain, and snow
- Procedural roads, railways, rivers, lakes, airports, ports, fuel stops, landmarks, and traffic
- A full garage, vehicle switching, persistent paint and customization, and vehicle damage
- NPC pedestrians and traffic, traffic lights, police, wanted levels, and airport takeoff/landing traffic
- Missions, free-play jobs, campaign progression, credits, medals, upgrades, and persistent career progress
- Split-screen local multiplayer, replay recording, photo mode, a minimap, compass, and world map
- Real rocket-stage physics, orbital flight, Moon and Mars travel, docking, re-entry, booster recovery, EVA, and lunar rovers
- Optional Firebase leaderboards and browser-local save data

## Game Modes

### Grand Prix

Choose one of five three-lap stages, select a vehicle, and optionally enable CPU rivals:

1. Beginner Oval Circuit
2. Over-Under Figure 8
3. The ZigZag Chicanes
4. Mountain Hairpins
5. Apex Pro Championship

Complete a stage to save a time, enter a racer name, and submit a local or Firebase-backed leaderboard entry.

### Free Play

Free Play is an endless procedural sandbox. The world adds and removes chunks around the player and includes:

- Forest, desert, wetlands, mountains, jungle, volcanic, city, snow, ocean, battlefield, and other biome areas
- Roads, intersections, railways and stations, rivers and lakes, tunnels, bridges, and ferries
- Airports, gates, taxiways, carriers, ports, hospitals, garages, repair zones, cable cars, and fuel depots
- Pedestrian and vehicle traffic, trains, fishing boats, ferries, cargo ships, and airport movements
- Enterable and detailed buildings, interiors, shops, stations, and local landmarks
- On-foot exploration and vehicle entry/exit
- Surface-dependent handling for roads, snow, sand, mud, ice, and other terrain
- Optional NPC traffic, police, free-play race beacons, weather events, railways, and split-screen

Free-play activities include street, river, sky, and checkpoint races; cargo and rescue jobs; sea rescues; wildfire response; lifeboat and fire-engine call-outs; freight and passenger trains; skydives; and shipping runs.

### War Mode

War Mode uses the free-play world with mission-specific bases, enemies, objectives, fuel limits, player health, lives, repair crates, and flares.

The **Operation Iron Tide** campaign contains 17 chapters:

- Air Superiority
- Strike the Airbase
- Armoured Push
- Convoy Ambush
- Naval Strike
- Hold the Line
- Deep Strike
- Eyes in the Sky
- Escort Duty
- Tanker Link
- Carrier Quals
- Strike from the Sea
- Hunter-Killer
- Doomsday
- Halo Drop
- Angel Overhead
- Stolen Wings

Missions offer Easy, Normal, and Hard difficulties, bronze/silver/gold medals, mission timing records, campaign credits, and permanent upgrades for armour, missile damage, fuel economy, and extra lives.

Mission types include air combat, bombing, reconnaissance, recon jamming, escort, aerial refueling, carrier launches and traps, submarine hunting, naval strikes, HALO jumps, armoured assaults, gunship support, vehicle theft, and base defense.

## Vehicles

Vehicles are grouped into land, air, water, military, rescue, and space categories.

### Land

Sports car, metro bus, semi truck, motorbike, Jeep, Formula 1 car, snowmobile, hovercraft, train, missile truck, battle tank, nuke truck, and on-foot character.

### Civilian and Commercial Air

Biplane, helicopter, airliner, seaplane, and water bomber.

### Military and Specialized Air

Fighter jet, F-35, F-22, F-14 Tomcat, SR-71, P-8 Poseidon, E-3 AWACS, B-2 Spirit, KC-135 tanker, CH-47 Chinook, V-22 Osprey, AC-130 gunship, attack helicopter, and submarine.

### Water

Speedboat, ultra boat, yacht, mega yacht, jet ski, container ship, aircraft carrier, D-class lifeboat, Atlantic 85, and Trent lifeboat.

### Space

Saturn V, STS shuttle, Nova, Eclipse spaceplane, SLS, Starship, Starship HLS, Falcon Heavy, and OTV spaceplane.

Each rocket has its own launch stack, stages, propellant and thrust model, staging sequence, payload, re-entry behavior, and recovery requirements. The full space simulation includes:

- Real-world-sized Earth, Moon, and Mars gravity, atmospheres, and orbital elements
- Reusable and expendable stages with fuel, thrust, drag, staging, and gravity turns
- Earth parking orbits, lunar transfer, trans-Mars injection, and conic-orbit displays
- Live apoapsis, periapsis, speed, altitude, fuel, and mission telemetry
- Time warping from the lower atmosphere through deep orbit
- Capsule heat shields, parachute descent, splashdown or recovery, and capsule repositioning
- Orbital entry and landing for the STS shuttle and Eclipse OTV-style spaceplane
- Space station rendezvous, docking, undocking, boarding, and propellant transfer
- Orbital tanker rendezvous and in-flight propellant transfer for Starship
- Moon, Mars, and Earth surface patches with terrain, craters, rocks, dust, and low-gravity physics
- Lunar Module descent, lunar orbit, Moon landing, ascent, rendezvous, and CSM docking
- Saturn V, SLS, Orion, Starship HLS, lunar surface, and Artemis-style lunar mission paths
- HLS elevators and lunar surface operation
- Lunar rovers and rover movement
- Moonwalk and orbital EVA
- Flag planting, jetpack gas, tether reeling, handrail climbing, and station EVA movement
- Falcon Heavy satellite deployment and booster recovery
- Nova and Falcon-style first-stage landing on landing zones or drone ships
- STS solid rocket booster parachute recovery
- Super Heavy tower catch and Starship launch/tower re-capture
- Mars arrivals through thin-air direct entry, landing burns, and Mars surface movement
- Re-entry plasma, radio blackout, and signal reacquisition
- Orbital mission objectives and award points

### Space Missions and Targets

The rocket runtime can travel from Earth to the Moon or Mars and includes the following major systems:

- **Saturn V:** first and second-stage flight, S-IVB burn, CSM extraction, lunar orbit, lunar module undocking, surface landing, ascent, rendezvous, re-entry, and splashdown
- **STS:** solid boosters, external tank, orbital insertion, payload-bay operations, spacewalk support, orbiting station access, and glide return
- **NOVA:** recoverable or reusable first-stage return to a landing zone or barge
- **Eclipse:** air-breathing ascent through lower atmosphere, rocket flight beyond the atmosphere, orbit, and glide/landing
- **SLS / Orion:** Artemis-style lunar transfer, Orion service module operation, lunar orbit, capsule separation, and Earth return
- **Starship:** booster staging, ship flight, orbital refueling, Mars transfer, heat-shield re-entry, belly-flop landing, and launch-site/tower recovery
- **Starship HLS:** trans-lunar flight, lunar orbit, surface landing, elevator-assisted moonwalk, lift-off, and return to Orion
- **Falcon Heavy:** side-boosters and centre-core recovery, second-stage flight, fairing separation, and 24-satellite deployment
- **OTV:** payload release, free-flying spaceplane control, payload-bay operations, orbital flight, and runway-capable return

The Moon has a generated cratered surface patch, lunar rocks, low gravity, a lunar rover, Moonwalk EVA, a landable patch under the vehicle, and optional landing pads. Mars uses red dust and rock, fewer softer craters, thin atmospheric drag, and 38% Earth gravity.

## Vehicle Garage

The in-game garage provides:

- Primary and accent paint
- Custom color pickers
- Standard, matte, and metallic finishes
- Classic, striped, and hyper styles
- Standard and chrome/rim wheel styles
- Headlight tint selection
- Engine-flame color selection
- Neon glow and vehicle underglow effects
- Vehicle-specific options
- Live vehicle rebuilding and reset

Garage and settings data persist in `localStorage`. Only settings and vehicles available in the current mode can be switched in-game.

## World and Environment

The pause menu and quick gear menu can control:

- Live or fixed dawn, day, dusk, and night
- Live or fixed clear, rain, storm, fog, and snow weather
- Live or fixed spring, summer, autumn, and winter seasons
- Low, normal, and high clouds
- Automatic weather transitions
- Tornadoes, sandstorms, and blizzards
- NPC traffic density and traffic lights
- Police, free-play races, and railway traffic
- World cohesion and surface handling
- Low, medium, and high LOD
- Performance, balanced, and graphics rendering profiles
- NPC debug information and chunk generation statistics
- Rotating or north-up minimap
- Compass, control hints, FPS, UI scale, camera shake, and high-contrast HUD

## Career and Jobs

Press `K` to open the free-play Job Board. Earn cash and reputation to raise a career level, unlock better jobs, and progress through the **Blue Horizon Rescue & Logistics** story.

Available jobs include:

- Rescue flights and sea rescues
- Cargo and port-container runs
- Street, river, sky, and aerial races
- Wildfire suppression
- Lifeboat and sinking-ship rescues
- Building-fire response
- Freight hauling and passenger train runs
- Skydiving
- Container ship shipping runs

## Cameras and Tools

Press `C` to cycle:

- Close follow
- Far follow
- Bumper view
- Cinematic side view

Other tools include:

- `M`: full-screen world map with landmark and route markers
- `O`: photo mode
- `P`: save an image during photo mode
- `R`: start or stop replay recording
- `P`: play a recorded replay
- `Esc`: pause, settings, garage, world, graphics, HUD, controls, biome, and debug menus

Replay and photo controls freeze or detach the normal vehicle controls so scenes can be inspected cleanly.

## Controls

Controls are vehicle-specific and are also shown by in-game hints and the pause menu.

| Action | Keyboard |
| --- | --- |
| Accelerate / climb / throttle | `W` |
| Brake / reverse / descend / throttle down | `S` |
| Steer / turn / bank | `A` / `D` |
| Pitch aircraft | Up / Down arrows |
| Handbrake | `Space` |
| Change camera | `C` |
| Cycle free-play vehicle | `V` |
| Open world map | `M` |
| Open Job Board | `K` |
| Pause / settings | `Esc` |
| Enter or exit vehicle / jump from aircraft | `F` |
| Toggle landing gear | `G` |
| Attack mode | `T` |
| Missile / main weapon | `F` or `Enter` |
| Cannon / held gun | `E` |
| Torpedo | `Q` |
| Catapult | `L` |
| Tailhook | `H` |
| Supersonic | `N` |
| VTOL, bomber release, wing sweep, or special mode | `B` |
| Osprey tilt | `B` |
| Radar jammer | `J` |
| Eject | `Y` |
| Trailer hitch | `U` |
| Sonar decoys | `X` |
| Photo mode | `O` |
| Record / stop replay | `R` |
| Play replay | `P` |
| Split screen | `F2` |
| Show control hint | `H` |

### Aircraft

- Fixed-wing aircraft use `W` / `S` for throttle and arrow keys for pitch.
- `A` / `D` banks an aircraft or turns some utility aircraft.
- `G` operates landing gear.
- `T` enables attack mode, bomb sights, weapon aiming, and fire controls.
- Fighters support missiles, cannons, flares, VTOL or swing-wing modes, tailhooks, catapult launches, and supersonic flight depending on the aircraft.
- Helicopters use `W` / `S` to climb or descend and arrow keys to move forward or backward.
- The Chinook, Osprey, and some rescue missions support hover, winching, sling loads, HALO jumps, or tilt-rotor operation.

### Sea, Land, and Special Vehicles

- Boats and ships use throttle and steering controls.
- Submarines use `Space` and `Shift` to dive or surface and support torpedoes and decoys.
- Tanks use turret and machine-gun controls.
- Trains support power, braking, coupling, and railway-yard points.
- Fire engines support ladder and hose operations.
- Water bombers and seaplanes can scoop water and press `Q` to drop it on fires.
- Semi trailers can be hitched or unhitch with `U`.

### Rocket and Spacecraft Controls

Rocket controls are stage-aware and the available actions are reported through on-screen flight messages.

- `W` / `S`: increase or reduce engine throttle
- Up / Down arrows: pitch
- Left / Right arrows or `A` / `D`: yaw or bank
- `Space`: countdown launch, drogue deployment, orbiter speed brake, or Eclipse launch at the pad
- `N`: launch, orbit, or landing autopilot; lunar orbit, descent, ascent, or re-entry assistance
- `B`: stage the stack, separate a capsule or module, return to a new rocket, or board/dock at a station
- `X`: undock the lunar module or switch Eclipse between air-breathing and rocket mode
- `T`: trans-lunar, trans-Mars, course correction, trans-Earth injection, or Moon return burn
- `Z`: cycle time warp
- `C`: cycle chase, wide, ground, and onboard cameras
- `F`: follow separated boosters, cores, parachuted stages, or return flights
- `G`: deploy or stow orbiter/spaceplane landing gear
- `M`: toggle the orbit, Moon, or Mars map
- `P`: call a tanker, open payload bays, deploy Falcon satellites, or release the OTV
- `R`: rendezvous with or undock from the station
- `Q`: toggle the docking camera
- `Y`: switch control to or from a deployed satellite
- `E`: begin EVA or board a lunar/space station hatch
- `H`: toggle the in-space mission/mission-objective panel

In orbit, docking uses `I` / `K`, `J` / `L`, and `U` / `O` for translation and `N` for a station hold or lunar autopilot when applicable.

### EVA, Lunar Rover, and Station Controls

- `E`: enter or exit EVA at a hatch
- `T`: toggle tether reeling when on EVA
- `G`: grab or release a space-station handrail
- `I` / `K`, `J` / `L`, `U` / `O`: move or climb while on EVA
- `R`: enter or leave a lunar rover
- `P`: plant a flag on the Moon
- `C` or `M`: toggle EVA cameras or the map
- On the Moon: `W` / `S` and arrow or camera-relative movement walk or hop in low gravity
- On the lunar surface: the rover has its own ground movement and speed controls

### Player 2 and Gamepads

Free Play supports split screen through `F2` or the pause menu.

Player 2 can use:

- Numpad `8` / `5`: acceleration or braking
- Numpad `4` / `6`: steering or turning
- Numpad `7` / `9`: climb or dive for jets
- Numpad `0`: fire
- A second browser gamepad

Split-screen supports player-one/player-two HP and gun rounds, plus races and shared world traffic.

## Touch Controls

Supported touch layouts automatically show controls for steering, throttle, braking, climb, and descent. Vehicle-specific actions remain available from the hint card and pause menu.

## Saving and Leaderboards

The game saves settings and vehicle customization under these `localStorage` keys:

- `gem8_settings`: interface and simulation settings
- `gem8_garage`: per-vehicle paint and customization
- `gem8_campaign`: campaign credits, chapter progress, and upgrades
- `gem8_career`: free-play cash, reputation, completed jobs, and story progress

Leaderboard records can be submitted locally or to Firebase. The browser reads Firebase configuration from:

- `__firebase_config`
- `__initial_auth_token`
- `__app_id`

Firebase can remain optional. Without valid browser configuration, the game disables the global leaderboard fallback and continues normally. Enable Firestore and Anonymous Authentication when configuring your own deployment.

## Getting Started

Because `v8.html` loads JavaScript modules and browser dependencies over HTTPS, serve the folder through a web server instead of opening it with `file://`.

### VS Code Live Server

1. Open this folder in VS Code.
2. Install or use the Live Server extension.
3. Open `v8.html`.
4. Launch Live Server and open the displayed URL.

### Python

```powershell
cd "C:\Users\jred3\OneDrive\Documents\Coding\Html\3Dgame"
python -m http.server 8080
```

Open `http://localhost:8080/v8.html`.

### Node.js

```powershell
npx serve .
```

Open the local URL printed by `serve`.

## Dependencies

- Three.js `0.128.0`
- Firebase JavaScript SDK `11.6.1`

An internet connection is required unless the dependencies are vendored locally and their import URLs are updated.

## Project Files

- `v8.html`: current main implementation
- `v8perf.html`: performance-oriented variant
- `v8.backup.html`: backup implementation
- `legacy/`: earlier development versions
- `README.md`: project documentation

## Troubleshooting

### Blank page or module loading failure

- Serve the files with HTTP or HTTPS.
- Check browser console errors.
- Confirm CDN access.
- Enable WebGL in a current desktop browser.

### Low frame rate

- Choose `PERFORMANCE` in graphics settings.
- Lower clouds and LOD.
- Reduce NPC density.
- Disable the minimap or debug overlays.
- Close other GPU-heavy browser tabs.

### Leaderboard submission fails

- Confirm Firebase client configuration.
- Enable Anonymous Authentication.
- Check Firestore rules and browser console errors.
- The game remains playable if Firebase is unavailable.

### Controls are unresponsive

- Release held keys or touch controls and refocus the browser.
- Press `Esc` to leave a menu or close the pause screen.
- Reconnect or reset the browser gamepad if input remains stuck.
