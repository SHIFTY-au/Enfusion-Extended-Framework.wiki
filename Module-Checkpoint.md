<img width="1600" height="456" alt="Checkpoint module overview" src="https://raw.githubusercontent.com/wiki/SHIFTY-au/Enfusion-Extended-Framework/images/CheckpointImage.png" />

# Module — Checkpoint

## What it does

The Checkpoint module turns a stretch of road into a working vehicle checkpoint. Civilian traffic spawns upstream, drives up to your roadblock and queues. The car at the front waits for a player to deal with it. Walk up to the driver's door and either:

- **Clear vehicle** — the car drives through the roadblock and despawns on the far side.
- **Detain vehicle** — the car pulls over into a detain bay. The crew get out and sit at the roadside, where you can order them around.

Not every car is innocent. Some carry contraband in the trunk, so search before you decide. A few detained cars will bolt for it, and a few crews turn hostile and fight. Traffic never stops, so there is always another car coming up the road.

Place one prefab, drop two markers on the road, and it works. No scripting needed.

---

## How it works

The module is made up of a component, two markers, two Scenario Framework actions and a set of player interactions.

**EEF_CheckpointComponent** is the brain. It sits on the checkpoint prefab and runs everything: picking a vehicle from the pool, spawning it with a crew, driving it up the road, holding the queue, and carrying out whatever the player decides. Vehicles are driven by the script along the road rather than by the AI, so they queue up neatly and stop where they should.

**EEF_CheckpointSpawnMarker** and **EEF_CheckpointDespawnMarker** are two marker entities that tell the checkpoint where traffic enters the road and where it leaves. The checkpoint prefab's origin is the **stop line**, where the front car halts. In the World Editor the markers draw a tall beacon so you can find them: **green = Spawn**, **red = Despawn**.

**EEF_ClearVehicleAction** and **EEF_DetainVehicleAction** are the interactions players use at a car's driver door. They are already built into the checkpoint vehicle prefabs.

**EEF_DetaineeActions** are the interactions available on a detained crew member: *Stand up / sit down*, *Send to roadside*, *Take into squad* and *Drop unit*.

**EEF_ScenarioFrameworkActionStartCheckpoint** and **EEF_ScenarioFrameworkActionStopCheckpoint** are trigger actions for switching the checkpoint on and off from your mission logic. The checkpoint starts on its own at world load, so you only need these if you want to control it.

---

## Setup

### Step 1 — Copy the scripts and prefabs

Unlike the smaller modules, the Checkpoint needs prefabs as well as scripts: the roadblocks, the vehicle pool, the crews and the markers. Everything is copied into your own project, so there is nothing else to install or subscribe to. The only dependency is the base Arma Reforger game.

**Scripts.** Copy these files into your `Scripts/Game/` folder:

- `EEF_CheckpointComponent.c`
- `EEF_CheckpointMarkerEntity.c`
- `EEF_ClearVehicleAction.c`
- `EEF_DetainVehicleAction.c`
- `EEF_DetaineeActions.c`
- `EEF_ScenarioFrameworkActionStartCheckpoint.c`
- `EEF_ScenarioFrameworkActionStopCheckpoint.c`

**Prefabs.** Copy these into your project, **keeping the same folder paths**:

| Copy this | Into |
|---|---|
| The whole `Checkpoint` folder (the checkpoint, markers, crew group and all 26 detainee prefabs) | `Prefabs/Checkpoint/` |
| The six `EEF_` files: `EEF_Roadblock_Small`, `EEF_Roadblock_Medium`, `EEF_Roadblock_Large`, `EEF_RoadblockPiece_Barrier`, `EEF_RoadblockPiece_Cone` and `EEF_ConeTraffic_NoCarve` | `Prefabs/Props/Infrastructure/` |
| `Checkpoint_S105_randomized.et` | `Prefabs/Vehicles/Wheeled/S105/` |
| `Checkpoint_S1203_cargo_randomized.et` | `Prefabs/Vehicles/Wheeled/S1203/` |
| `Checkpoint_T601_base.et` | `Prefabs/Vehicles/Wheeled/T601/` |
| `Checkpoint_UAZ452_cargo_CIV_randomized.et` | `Prefabs/Vehicles/Wheeled/UAZ452/` |
| `Checkpoint_UAZ469_covered_CIV_randomized.et` | `Prefabs/Vehicles/Wheeled/UAZ469/` |
| `Checkpoint_Ural4320_transport_CIV_randomized.et` and `Checkpoint_Ural4320_tanker_CIV_randomized.et` | `Prefabs/Vehicles/Wheeled/Ural4320/` |
| `Checkpoint_V2101_base.et` | `Prefabs/Vehicles/Wheeled/V2101/` |

Two things matter here:

- **Keep the folder paths exactly as shown.** The script looks the prefabs up by path, so a prefab in the wrong folder will not be found.
- **Copy each `.meta` file along with its prefab.** Every `.et` has a matching `.et.meta` beside it. The `.meta` holds the file's ID, which the script and the prefabs use to find each other. Without it, Workbench gives the copy a new ID and the links break.

As with scripts, create any missing folders inside Workbench's Resource Browser rather than in Windows Explorer, then drop the files in. Workbench will pick them up shortly after.

Your world also needs the basics from the [Getting Started](Getting-Started) guide, in particular an **SCR_AIWorld** with navmeshes (the crews are AI) and a player spawn point.

---

### Step 2 — Pick a road

Find a stretch of road at least **150 m** long with a gentle slope. A straight road is easiest. Steep roads can stop weaker vehicles from pulling away.

---

### Step 3 — Place the checkpoint

From `Prefabs/Checkpoint/`, drag one of these onto the road:

- `EEF_Checkpoint_Small.et`
- `EEF_Checkpoint_Medium.et`
- `EEF_Checkpoint_Large.et`

They are the same checkpoint with a different sized roadblock. The prefab's origin is the stop line, so place it where you want the front car to halt, and rotate it so the roadblock sits across the road. Each prefab comes with its roadblock props, one Spawn marker and one Despawn marker.

---

### Step 4 — Position the markers

Both markers are children of the checkpoint. Select each in the hierarchy and move it:

1. Move the **Spawn** marker (green beacon) onto the road, **upstream** of the roadblock. This is where traffic appears.
2. Move the **Despawn** marker (red beacon) onto the road, **downstream** of the roadblock. This is where cleared cars disappear.

Both markers must sit **on** the road. A marker that is off the road fails the spawn check and no cars will spawn from it.

For more than one feeder road, drag extra `EEF_Checkpoint_SpawnMarker.et` prefabs onto the checkpoint in the hierarchy.

---

### Step 5 — Check the queue fits

The queue has one slot per vehicle, so the road before the stop line must be at least:

`(Max Concurrent - 1) x Queue Slot Spacing` metres long

With the defaults that is 4 vehicles at 18 m, so about 54 m of road.

---

### Step 6 — Test it

Hit play. With **Debug Spawn Path** on (the default), the road path from each Spawn marker to the Despawn marker is drawn once when the checkpoint starts: **green = passed**, **red = failed**. If the road chain stops short of the Despawn marker, a label shows where it ends. Fix any red path by moving the marker back onto the road.

Then walk to the front car and use it:

1. Wait for a car to reach the front of the queue and stop.
2. Walk to its **driver door** (on foot, not in a vehicle) and open the interaction menu.
3. Choose **Clear vehicle** to wave it through, or **Detain vehicle** to pull it over.
4. Search the trunk with the normal inventory interaction to look for contraband.
5. After detaining, use the actions on the crew: **Stand up / sit down**, **Send to roadside**, **Take into squad** or **Drop unit**.

> For a quick demo, raise **Flee Chance** and **Hostile Chance** so players see those outcomes quickly. Turn **Debug Log** off for a final mission.

---

## Dressing up the roadblock

The roadblock that comes with each prefab is only a starting point. Make it your own: add sandbags, emplacements, barriers, signs, watchtowers, lights or whatever suits your mission. Drag the props into the World Editor and parent them to the checkpoint so they move with it.

The checkpoint relies on the road around it staying usable, though, so **every time you change the set dressing, test that it still works.** Props that sit in the wrong place can block the cars or the detain bays and quietly break the checkpoint. After any change, play it and check:

1. **Spawn to despawn.** The car can get from the Spawn marker to the Despawn marker. With **Debug Spawn Path** on, every path should draw **green**. A red path or a label showing where the road chain ends short means something is wrong.
2. **Scripted pathing.** Turn on **Debug Visuals** and watch a car drive. Its lane path should run smoothly through the roadblock with no props in the way. The car should not clip, snag or stall on your additions.
3. **Stop gates.** The car at the front of the queue stops at the stop line (the orange point), and the cars behind it stop at their queue gates (the blue points), with nothing from your set dressing in the road in front of them.
4. **Detain slots.** Detain enough cars to fill every bay (**Max Detained**). Each one should pull over and park cleanly, and the crew should be able to get out and sit at the roadside. Keep the bays and the verge beside them clear of emplacements and sandbags.
5. **Clear.** A cleared car drives through the roadblock and reaches the Despawn marker without touching anything.

Turn **Debug Visuals** off again for your final mission. If a car gets stuck or a test fails, move or remove the last prop you added and test again.

---

## Starting and stopping from a scenario

The checkpoint starts automatically at world load. To control it from a Scenario Framework trigger, give the checkpoint entity a name in the World Editor, then add one of these to the trigger's actions and enter that name:

- **EEF_ScenarioFrameworkActionStartCheckpoint** starts it.
- **EEF_ScenarioFrameworkActionStopCheckpoint** stops it. Enable **Cleanup On Stop** to delete the spawned vehicles and crews as well.

A Stop action is the usual way to use these, for example to shut the checkpoint down when an objective completes.

---

## Using your own vehicles

Only the vehicles in the checkpoint pool carry the Clear and Detain actions. If you want a different vehicle in the pool, copy the action entries from `Prefabs/Vehicles/Wheeled/S105/Checkpoint_S105_randomized.et` onto your vehicle's driver door context in its **ActionsManagerComponent**.

---

## Configuration Reference

### EEF_CheckpointComponent

#### Vehicles

Tick the vehicles that may spawn.

| Property | Default | Description |
|---|---|---|
| Use S105 | `true` | Skoda 105 (car). |
| Use S1203 | `true` | Skoda 1203 (van). |
| Use T601 | `false` | T601 (Rally DLC car). Off by default: it has a 19 kW engine and cannot climb steep roads, even driven by a player. |
| Use UAZ452 | `true` | UAZ-452 (van). |
| Use UAZ469 | `true` | UAZ-469 (covered jeep). |
| Use Ural Transport | `true` | Ural-4320 transport truck. |
| Use Ural Tanker | `true` | Ural-4320 tanker. |
| Use V2101 | `true` | V2101 (truck). |

#### Traffic

| Property | Default | Description |
|---|---|---|
| Wait For Players | `true` | Wait for a player to spawn into the world before any traffic appears. Cars spawned while every player is still on a menu cannot get their crew seated. Untick for a Game Master only session. |
| Spawn Interval Min | `12.0` | Minimum seconds between spawns. The real gap is random between min and max so traffic arrives at varying intervals. |
| Spawn Interval Max | `20.0` | Maximum seconds between spawns. |
| Max Concurrent | `4` | Maximum vehicles alive at once. This is also the **queue length**, so see Step 5 above. |

#### Checkpoint

| Property | Default | Description |
|---|---|---|
| Queue Slot Spacing | `18.0` | Metres between queue slots, walking back from the stop line along the road. Must clear the longest vehicle in the pool plus a gap (for example a 7.5 m truck plus 5 m). |
| Max Detained | `3` | Number of detain bays, which is how many cars can be detained at once. Each bay is further along the road than the last. |
| Detain Slot Spacing | `7.0` | Metres along the road between detain bays. Must clear an angled car (about 4-5 m). |
| Detained Lifetime | `180.0` | Seconds a detained car and its crew stay before they are removed. `0` = never (they pile up). A car a player has taken over is left alone; only the crew are removed. |
| Pull Over Distance | `3.0` | Metres a detained car drives straight on past the stop line before it turns left across the road. Make it long enough to clear the roadblock pieces. |
| Pull Over Angle | `60.0` | Angle in degrees from the road direction at which a detained car turns left across the opposing lane to its bay. |
| Pull Over Offset | `0.0` | A detained car parks with its centre in the middle of the opposing lane. This moves it further left (positive) or back toward its own lane (negative), in metres. |

#### Road

| Property | Default | Description |
|---|---|---|
| Parallel Bay Spacing | `14.0` | Single-lane roads only: metres along the road between detain bays. Must be longer than the longest car in the pool plus the move out to the verge (a 7.5 m truck needs about 14). |

#### Run away

| Property | Default | Description |
|---|---|---|
| Flee Chance | `0.05` | Chance (0 to 1) that a car ordered detained bolts instead of pulling over. If every detain bay is already taken, the car always runs. |
| Flee Speed Kmh | `80.0` | Speed in km/h a fleeing car drives at once the AI has taken over. |

#### Hostile

| Property | Default | Description |
|---|---|---|
| Hostile Chance | `0.03` | Chance (0 to 1), rolled when a car first starts driving and again each time it reaches a queue gate, that its crew turns hostile. The crew switch to the side opposing the nearest player, get a rifle or pistol, climb out and attack. The car stays where it stopped as a blockage. |

#### Contraband

| Property | Default | Description |
|---|---|---|
| Contraband Chance | `0.25` | Chance (0 to 1) that a spawned vehicle carries contraband (loose weapons, ammo or explosives in its inventory). The roll only happens while the detain bays can take it: at least one bay is free, and there are more free bays than contraband cars already on the road that have not been detained. |
| Contraband Prefabs | *(empty)* | Item prefabs to pick from (one random pick per item). Leave empty to use the built-in vanilla list of rifles, pistols, magazines, grenades, mines and C4. |

#### Tuning

| Property | Default | Description |
|---|---|---|
| Max Vehicle Lifetime | `300.0` | Failsafe: force-despawn a vehicle that has been alive this many seconds without finishing its route (stuck, piled up). `0` = never. |

#### Debug

| Property | Default | Description |
|---|---|---|
| Debug Log | `true` | Prints checkpoint events to the console. Useful during setup — turn off for final missions. |
| Debug Spawn Path | `true` | Draws the road path from each Spawn marker to the Despawn marker once when the checkpoint starts, then removes it after a minute (Workbench and client only). Green = the marker passed the spawn check, red = it failed. A label shows where the road chain ends if it stops short. |
| Debug Visuals | `false` | Draws the scripted drive while playing (Workbench and client only): lane path, where each car should be, the look-ahead target, the stop point, the queue gates and a status label. |

---

### EEF_ScenarioFrameworkActionStartCheckpoint

| Property | Default | Description |
|---|---|---|
| Checkpoint Entity Name | *(empty)* | Name of the checkpoint entity in the World Editor. Must carry an **EEF_CheckpointComponent**. |

---

### EEF_ScenarioFrameworkActionStopCheckpoint

| Property | Default | Description |
|---|---|---|
| Checkpoint Entity Name | *(empty)* | Name of the checkpoint entity in the World Editor. Must carry an **EEF_CheckpointComponent**. |
| Cleanup On Stop | `true` | Deletes the spawned vehicles and their occupants when the checkpoint stops. |
