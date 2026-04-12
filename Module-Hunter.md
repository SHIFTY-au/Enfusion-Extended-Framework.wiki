<img width="1595" height="446" alt="image" src="https://github.com/user-attachments/assets/92f7c131-46dd-4f62-8bbd-e63b36085542" />

# Module — Hunter
 
## What it does
 
The Hunter module creates a persistent AI threat that tracks and pursues players throughout a mission. Once activated, AI groups spawn on the edge of a radius around the players and are given waypoints pushing them toward the group. As players move the AI follows, waypoints refresh on a timer so the hunters never lose the scent. Wipe out a group and the spawner replaces it on the next cycle. The pressure never fully lets up.
 
To give the AI a tactical feel, hemisphere filtering lets you spawn AI behind players to chase them, in front to cut them off, or randomly to keep things unpredictable. Illumination flares can fire on spawn and periodically above active groups, signalling that the hunters are closing in.
 
The module also handles players splitting up, AI can converge on the mean player position, divide between separate clusters, or have each group independently track its nearest player.
 
The Hunter is designed to be switched on and off via Scenario Framework trigger actions, so you can tie it to mission events — activate it when players reach an area, deactivate it when an objective is complete.
 
---
 
## How it works
 
The Hunter module is made up of four scripts, each with a distinct job.
 
**EEF_HunterTrackerComponent** is the brain. It runs silently in the background, continuously tracking every living player's position. From that it calculates a centerpoint, a movement vector showing which direction the group is heading, and clusters for when players split up. Everything the spawner does is driven by data this component provides.
 
**EEF_HunterSpawnerComponent** is the muscle. It uses the tracker's data to decide where to spawn AI groups, places them on the map, assigns waypoints toward the players, and refreshes those waypoints on a timer so the AI stays on the hunt. It also handles flares, cleanup of distant or dead groups, and enforcing the group cap.
 
**EEF_ScenarioFrameworkActionStartHunter** is a trigger action you place on a Scenario Framework trigger in the World Editor. When that trigger fires, the Hunter activates.
 
**EEF_ScenarioFrameworkActionStopHunter** does the opposite, stops the Hunter when a trigger fires, with an option to clean up all active AI groups at the same time.
 
The Tracker and Spawner sit as components on your GameMode entity. The Start and Stop actions live on whatever triggers you use to control the Hunter during your mission.
 
---
 
## Setup
 
### Step 1 — Copy the scripts
 
Copy the following files into your `Scripts/Game/` folder:
 
- `EEF_HunterTrackerComponent.c`
- `EEF_HunterSpawnerComponent.c`
- `EEF_ScenarioFrameworkActionStartHunter.c`
- `EEF_ScenarioFrameworkActionStopHunter.c`
 
Workbench will reload scripts automatically once the files are in place.
 
---
 
### Step 2 — Add components to the GameMode entity
 
In the World Editor, find your **GameMode** entity in the hierarchy and select it. In the **Object Properties** panel:
 
1. Add **EEF_HunterTrackerComponent**
2. Add **EEF_HunterSpawnerComponent**
 
Both components must be on the same GameMode entity. The Spawner will throw an error on startup if it cannot find the Tracker.
 
---
 
### Step 3 — Configure the Spawner
 
With the GameMode entity still selected, find **EEF_HunterSpawnerComponent** in the Object Properties panel and configure it. At minimum you need to:
 
- Set **Group Prefab** to the AI group you want to spawn
- Set **Flare Prefab** if you want illumination flares (optional but recommended)
 
Everything else has sensible defaults to get you started. See the Configuration Reference below for the full breakdown.
 
---
 
### Step 4 — Set up your start and stop triggers
 
The Hunter is controlled by Scenario Framework trigger actions. In your World Editor:
 
1. Place a **SCR_BaseTriggerEntity** where you want the Hunter to activate — e.g. when players enter a zone
2. In the trigger's properties, find the **Finished Actions** or **Entity Left Actions** list
3. Add **EEF_ScenarioFrameworkActionStartHunter** to start the Hunter
4. Optionally place a second trigger and add **EEF_ScenarioFrameworkActionStopHunter** to stop it — enable **Cleanup On Stop** if you want active AI groups deleted when it fires
 
---
 
### Step 5 — Test it
 
Hit play in the editor and move your player into the start trigger zone. You should see Hunter spawn log messages in the console if **Debug Log** is enabled on the Spawner component. AI groups should spawn on the edge of the hunt radius and begin moving toward you.
 
---
 
## Configuration Reference
 
### EEF_HunterTrackerComponent
 
| Property | Default | Description |
|---|---|---|
| Update Interval | `3.0` | How often in seconds the tracker polls player positions and recalculates the centerpoint and movement vector. Lower values are more responsive but slightly more expensive. |
| Cluster Radius | `150.0` | Distance in metres within which players are considered part of the same cluster. Increase this if you want the AI to treat loosely spread players as one group. Decrease it for tighter split detection. |
 
---
 
### EEF_HunterSpawnerComponent
 
#### Spawn Settings
 
| Property | Default | Description |
|---|---|---|
| Hunt Radius | `300.0` | Radius in metres around the player centerpoint. AI groups spawn on the edge of this circle. Keep in mind that spawning too close risks AI appearing within player line of sight. |
| Spawn Interval | `45.0` | How often in seconds the spawner attempts to spawn a new group. Reduce for relentless pressure, increase for a slower build. |
| Max Active Groups | `4` | Maximum number of AI groups alive at any one time. Once this cap is reached no new groups spawn until one is eliminated. |
| Group Prefab | *(empty)* | The AI group prefab to spawn. **Required** — nothing will spawn without this set. |
| Max Spawn Attempts | `6` | How many times the spawner tries to find a valid spawn point before skipping the cycle. Rarely needs changing. |
 
#### Hemisphere Settings
 
| Property | Default | Description |
|---|---|---|
| Hemisphere Mode | `BOTH` | Controls which side of the players AI spawns on relative to their movement direction. `CHASE` spawns behind, `BLOCK` spawns ahead, `RANDOM` alternates, `BOTH` ignores movement direction entirely. |
| Hemisphere Angle | `60.0` | Half-angle in degrees of the spawn cone. `90` is a full hemisphere, `45` is a tighter cone. Only applies when Hemisphere Mode is `CHASE`, `BLOCK`, or `RANDOM`. |
 
#### Waypoint Settings
 
| Property | Default | Description |
|---|---|---|
| Waypoint Prefab | `AIWaypoint_Move.et` | The waypoint prefab used to direct AI toward players. The default is fine for most missions. |
| Waypoint Scatter | `80.0` | How many metres from the target centerpoint waypoints are randomly offset. Stops all groups converging on the exact same point. |
| Auto Refresh Waypoints | `true` | Continuously refreshes AI waypoints so groups keep chasing as players move. Recommended to leave this on. |
| Waypoint Refresh Interval | `15.0` | How often in seconds waypoints are refreshed. Lower values keep AI more accurately on target but generate slightly more traffic. |
 
#### Player Split Handling
 
| Property | Default | Description |
|---|---|---|
| Player Mode | `CENTROID` | How AI groups handle players that are spread across the map. `CENTROID` targets the mean player position, falling back to the largest cluster if spread exceeds the dispersion threshold. `SPLIT` divides AI groups between detected clusters. `NEAREST` has each group independently chase its nearest player. |
| Dispersion Threshold | `300.0` | CENTROID mode only. If the distance between the furthest apart players exceeds this value, the spawner switches to targeting the largest player cluster instead of the mean position. |
 
#### Cleanup Settings
 
| Property | Default | Description |
|---|---|---|
| Cleanup Distant | `true` | Automatically removes AI groups that have wandered too far from the players. Recommended to leave on to avoid groups accumulating away from the action. |
| Cleanup Distance | `600.0` | Distance in metres beyond which a group is considered too far and deleted. Should be comfortably larger than your Hunt Radius. |
 
#### Flare Settings
 
| Property | Default | Description |
|---|---|---|
| Flare On Spawn | `true` | Spawns an illumination flare at the AI spawn point when a new group appears. Gives players a dramatic visual signal that hunters have arrived. |
| Flare Prefab | *(empty)* | The prefab to use for flares. Required for any flare feature to work. |
| Periodic Group Flare | `false` | Periodically spawns a flare above each active AI group while hunting. Groups are staggered so they don't all fire simultaneously. |
| Group Flare Interval | `60.0` | How often in seconds the periodic flare fires above each group. |
| Group Flare Height | `20.0` | Height in metres above the group to spawn the flare. |
 
#### Debug
 
| Property | Default | Description |
|---|---|---|
| Debug Log | `true` | Prints spawn, waypoint, and cleanup events to the console. Useful during setup — turn off for final missions. |
 
---
 
### EEF_ScenarioFrameworkActionStopHunter
 
| Property | Default | Description |
|---|---|---|
| Cleanup On Stop | `true` | When the stop action fires, delete all currently active AI groups. Recommended unless you want AI to persist after the Hunter is deactivated. |