# Enfusion Extended Framework (EEF)
My aim is to make Arma Reforger mission making less of a headache.

Arma Reforger's Workbench is powerful but it has a steep learning curve - and when you just want to get a fun mission running with your mates, the last thing you want is to spend hours figuring out game mode setup. EEF is a modular scripting framework that tries to help by doing some of the heavy lifting in the background. Each module is designed to be dropped into your mission, configured with a few options, and just work.

EEF won't build your mission for you, but it'll handle a lot of the heavy lifting so you can focus on the fun stuff - I hope.

---

## Getting Started

New to EEF? Start here. The Getting Started guide walks you through installing EEF and getting your world ready - from a blank project to a working game mode in as few steps as possible.

👉 **[Getting Started](Getting-Started)**

---

## Modules

Each module is independent. Add only what your mission needs.

| Module | What it does |
|---|---|
| [Hunter](Module-Hunter) | Spawns AI groups that continuously hunt players across the map, with configurable spawn behaviour, waypoint tracking, and split-group handling. |
| [Injury on Spawn](Module-Injury-On-Spawn) | Applies random crash-survival injuries to players when they spawn, simulating a downed aircraft or vehicle scenario. |
| [Patrol](Module-Patrol) | Places AI groups in a defined zone that continuously patrol with randomised waypoints, and with speed and formation settings. |
| [Helicopter Control](Module-Helicopter-Control-Component) | Adds helicopter waypoint flight with smooth approach, configurable landing behaviour, and a controlled physics handoff for natural touchdown. |
| [Checkpoint](Module-Checkpoint) | Turns a road into a vehicle checkpoint where civilian traffic queues at a roadblock and players clear or detain each car, with contraband, runners and hostile crews to keep them honest. |

---

## A note on complexity

Some Workbench concepts come up across multiple modules — things like the Plugin Wizard, game mode entities, and component setup. The Getting Started guide covers these once so the module pages can stay focused on what matters: getting that module running in your mission.