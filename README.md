# City of Shadows

A browser-based 3D third-person open-world driving, combat, and exploration prototype set in downtown **San Vega**, built with **Three.js**, **Rapier3D**, **TypeScript**, and **Vite**.

---

## Overview

Play as **Alex Carter** in a living 6×6-block downtown district featuring dynamic day/night cycles, physics-driven vehicles, procedural city generation, AI traffic and pedestrians, melee and gunplay combat, local businesses, and a 5-star witness-based police pursuit system.

## Key Features

- **Downtown San Vega:** A 6×6 road grid (`BLOCK = 72 m`) with 92 procedurally textured buildings, a central fountain park, a parking plaza, distant skyline silhouettes, and a full day/night cycle with dynamic sky, stars, streetlights, and vehicle headlights.
- **Living Traffic:** 8 procedural vehicle types (`sedan`, `hatch`, `suv`, `van`, `taxi`, `police`, `truck`, `bus`) that follow lanes, obey traffic signals at the 16 interior intersections, yield on left turns, pull around stopped obstacles, honk, and turn into loose physics bodies when rammed.
- **Pedestrians & Turf:** 10 rigged avatars across 8 roles (`resident`, `office worker`, `tourist`, `student`, `shopkeeper`, `security guard`, `police officer`, `gang member`) that wait for crosswalk signals, chat, visit shops, flee from horns or gunfire, and defend gang turf.
- **Vehicles & Damage:** Physics-simulated sports car with chase, far-chase, interior, and hood cameras; real-time vertex-level panel denting, power loss, broken headlights, smoke, fire, and explosions. **Martinez Motors** offers drive-in repairs/resprays (`$150`, also clears an active police search) and burnt-out car rebuilds (`$400`).
- **Combat & Arsenal:** 3-hit unarmed combos, kicks, blocking with a 2× counterattack window, invulnerable dodges, and 5 weapons (`Fists`, `Baseball bat`, `VG-9 pistol`, `Wasp SMG`, `Harbor 12 shotgun`) plus armor vests from **Iron Anchor Supply**.
- **Police & Wanted System:** Crimes are only reported when witnessed or heard (and 911 calls can be interrupted before going through). Five wanted levels escalate patrol cars and armed officers; break line of sight to escape, or get busted if caught standing still.
- **Businesses & Inventory:** 7 downtown shops with opening hours (`Iron Anchor Supply`, `Rosa's Diner`, `Night Owl Market`, `Blue Heron Café`, `Luna Noodle Bar`, `Harbor Pharmacy`, `The Copper Tap`), carryable healing items, and IndexedDB save/load persistence.
- **Audio, UI & Map:** 100% procedural Web Audio sound synthesis (engine, skids, horn, sirens, gunshots, footsteps), rotating circular minimap, and an interactive full map (`M`) with clickable waypoints and road routing.

---

## Controls

### On Foot
| Key | Action |
| :--- | :--- |
| `W A S D` / Arrows | Move |
| `Mouse` | Camera look (click view to capture mouse) |
| `Shift` | Sprint |
| `Z` | Toggle walk / jog |
| `X` | Toggle crouch |
| `Space` | Jump / climb ledge |
| `E` | Enter car, enter shop, or talk |
| `F` | Use carried healing item |
| `Left Click` / `J` | Punch, swing, or fire |
| `Right Mouse` | Aim |
| `V` | Kick |
| `Q` (hold) | Block |
| `Q + Space` | Dodge |
| `1–5` / Mouse Wheel | Switch weapon |
| `R` | Reload |
| `C` | Cycle camera mode |

### Driving
| Key | Action |
| :--- | :--- |
| `W` | Accelerate |
| `S` | Brake / reverse |
| `A` / `D` | Steer |
| `Space` | Handbrake |
| `H` | Horn |
| `E` | Exit car (when slow) |
| `R` | Flip car upright |
| `T` | Repair & respray at Martinez Motors |
| `C` | Cycle camera (Chase / Far chase / Interior / Hood) |

### General
| Key | Action |
| :--- | :--- |
| `M` | Open/close map (click to set or clear waypoint) |
| `Esc` / `P` | Pause |

---

## Tech Stack

- **3D & Post-Processing:** Three.js (WebGL 2, ACES Filmic tone mapping, PCF soft shadows, `Sky`, `PMREMGenerator`, `UnrealBloomPass`, `GTAOPass`)
- **Physics:** Rapier3D (`@dimforge/rapier3d-compat`)
- **Audio & Persistence:** Web Audio API, IndexedDB
- **Tooling & Testing:** TypeScript, Vite, Playwright
