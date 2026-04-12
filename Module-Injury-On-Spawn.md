# Module — Injury on Spawn
 
## What it does
 
The Injury on Spawn module applies randomised crash survival injuries to every player when they spawn. A random selection of limbs are damaged to a configurable health range, and optionally one of those limbs is set bleeding. No two spawns are the same.
 
It is designed to set the scene for survival-style missions like a downed aircraft, a crashed vehicle, or an ambushed convoy. Players spawn already hurt and in need of medical attention, creating immediate pressure before the mission has even started.
 
---
 
## How it works
 
A single script handles everything.
 
**EEF_CrashSurvivorComponent** sits on the GameMode entity and listens for the player spawn event. When a player spawns, it waits 500ms to ensure the character is fully initialised, then randomly selects between one and three limbs, reduces their health to somewhere within the configured range, and optionally applies bleeding to one of them. It runs automatically. No triggers or actions required.
 
---
 
## Setup
 
### Step 1 — Copy the script
 
Copy the following file into your `Scripts/Game/` folder:
 
- `EEF_CrashSurvivorComponent.c`
 
Workbench will reload scripts automatically once the file is in place.
 
---
 
### Step 2 — Add the component to the GameMode entity
 
In the World Editor, find your **GameMode** entity in the hierarchy and select it. In the **Object Properties** panel:
 
1. Add **EEF_CrashSurvivorComponent**
 
That's it. The component hooks into the player spawn event automatically.
 
---
 
### Step 3 — Configure and test
 
Adjust the settings to suit your mission's tone. Hit play in the editor and spawn in. Check the console for injury log messages if **Debug Log** is enabled you should see which limbs were affected and their health values.
 
---
 
## Configuration Reference
 
### EEF_CrashSurvivorComponent
 
| Property | Default | Description |
|---|---|---|
| Min Limb Health | `0.4` | Minimum health a damaged limb can be set to. `0.0` is nearly dead, `1.0` is full health. Lower this for more severe injuries. |
| Max Limb Health | `0.8` | Maximum health a damaged limb can be set to. Keep this below `1.0` to ensure injuries are visible and meaningful. |
| Min Injured Limbs | `1` | Minimum number of limbs to injure per player. |
| Max Injured Limbs | `3` | Maximum number of limbs to injure per player. |
| Apply Bleeding | `true` | If enabled, at least one injured limb will also be set bleeding. Strongly recommended for survival scenarios — forces players to treat wounds before moving out. |
| Debug Log | `true` | Prints injury details to the console on each spawn. Useful during setup — turn off for final missions. |