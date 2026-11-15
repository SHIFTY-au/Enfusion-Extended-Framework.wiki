# Getting Started
 
This guide walks you through everything you need to get a basic mission running with EEF, from a blank Workbench project to a playable world. Take it one step at a time and you'll be ready to drop in modules at the end.
 
> **Note:** The world setup steps and the script setup steps can be done in either order. Do whatever feels natural.
 
---
 
## Part 1 — Set Up Your Addon Project
 
### Step 1 — Create your project
 
In the **Enfusion Workbench Launcher** (the project list screen before anything opens):
 
1. Click **Create New**
2. Name it something like `My Cool Campaign`
3. Set the directory to somewhere sensible outside your Arma installation folder — e.g. `C:\ArmaProjects\MyCoolCampaign`
4. Make sure **Arma Reforger** is listed as a dependency
5. Click **OK**
 
---
 
### Step 2 — Create the Scripts folder structure
 
Once your project is open, check your **Resource Browser** for the following folder structure:
 
```
MyCoolCampaign/
└── Scripts/
    └── Game/
```
 
If it's not there, don't create it manually in Windows Explorer. Do it inside Workbench:
 
1. Right-click your addon's root folder in the Resource Browser → **New Folder** → name it `Scripts`
2. Right-click `Scripts` → **New Folder** → name it `Game`
 
> Enfusion will silently ignore any `.c` files that aren't inside a properly created module folder structure. Always create folders through the Resource Browser.
 
---
 
### Step 3 — Copy in the EEF module scripts
 
Copy any EEF module `.c` files you want to use into the `Scripts/Game/` folder. Workbench will reload game scripts automatically and the files should appear in your Resource Browser shortly after.
 
You don't need to copy all modules — only include what your mission needs.
 
---
 
## Part 2 — Set Up Your World
 
### Step 1 — Open a world
 
In the Resource Browser navigate to:
 
```
ArmaReforger > worlds > [desired map]
```
 
Open the world file, e.g. `Eden.ent`. The World Editor will open and load the map.
 
---
 
### Step 2 — Create a sub-scene
 
Once the world is open:
 
1. In the top left select **Create New World → Sub-scene (of current world)**
2. When prompted to save, navigate to your project folder
3. Create a new folder called `Worlds`
4. Save your sub-scene with whatever name you like — your mission or campaign name works well
 
> A note, to keep things tidy I create a sub folder within `Worlds` for each mission and save the `.ent` inside. You can have multiple missions per project.
---
 
### Step 3 — Run the Game Mode Setup wizard
 
This wizard creates all the core manager entities your mission needs automatically.
 
1. Open the **Plugins** menu along the top of the World Editor
2. Select **Game Mode Setup**
3. In the popup, choose a template:
 
| Template | Use for |
|---|---|
| `Conflict.conf` | The Conflict game mode by Bohemia Interactive |
| `GameMaster.conf` | Zeus-style game master missions |
| `ScenarioFramework.conf` | Scripted scenarios without Game Master capability |
 
4. Follow through the wizard, let it scan the world, and allow it to create the missing entities
 
> The wizard will also create a **mission header** for your scenario — this contains the details shown in the mission browser like author name, description, and preview images.
 
> **Two entities will require manual setup after the wizard completes** — the Map Entity and SCR_AIWorld. These are covered in the next steps.
 
---
 
### Step 4 — Configure SCR_AIWorld (Navmeshes)
 
This is important — without it AI cannot navigate the world.
 
In your World Editor hierarchy find the **SCR_AIWorld** entity and select it. In the **Object Properties** panel you will see three **NavmeshWorldComponent** entries listed.
 
For each one:
 
1. Select the **NavmeshWorldComponent** from the component list
2. Under **Navmesh Settings** select **Set Class** for the Navmesh Files Config
3. Under **Navmesh File** click the `...` button and navigate to the corresponding file
 
Load the following three files, one per NavmeshWorldComponent (replace `Eden` with your map name):
 
- `GM_Eden.nmn` — infantry navmesh
- `GM_Eden_vehicles.nmn` — vehicle navmesh
- `LowResEden.nmn` — low resolution navmesh
 
---
 
### Step 5 — Configure the Map Entity
 
> ⚠️ **This step needs verification** — the exact purpose of the Map Entity is not fully documented here yet. What is known is that you set the **Map Geometry Data** to the map's corresponding `.topo` file and the **Satellite Background Image** to the map's `.edds` satellite file. This will be updated once confirmed.
 
---
 
### Step 6 — Managers worth knowing about
 
The wizard sets these up for you but they are worth being aware of as you configure your mission:
 
- **Faction Manager** — defines which factions are in the mission and which are playable. **You will need to set a playable faction**
- **Loadout Manager** — configure the gear and loadouts available to players
- **GameMode** (e.g. `GameModeEditor`) — controls respawns, splash screens, briefings, name tags, and more. Of particular note is the **SCR_RespawnSystemComponent** — by default it uses `MenuSpawnLogic` so players select their own loadout and spawn point. You can also force a faction here.
 
---
 
### Step 7 — Place a player spawn point
 
In the Resource Browser, search for `spawnpoint` to find spawn point entities. _To filter further, search `spawnpoint .et` to narrow results to entity files only._
 
Place the spawn point matching your playable faction — e.g. `SpawnPoint_US.et` for a US faction mission.
 
---
 
## You're ready — now add your modules
 
With your world set up you can now add EEF modules to your mission. Each module has its own setup guide:
 
| Module | What it does |
|---|---|
| [Hunter](Module-Hunter) | Spawns AI groups that continuously hunt players across the map, with configurable spawn behaviour, waypoint tracking, and split-group handling |
| [Injury on Spawn](Module-Injury-On-Spawn) | Applies random crash-survival injuries to players when they spawn, simulating a downed aircraft or vehicle scenario |
| [Patrol](Module-Patrol) | Places AI groups in a defined zone that continuously patrol with randomised waypoints, speed, and formation settings |
| [Checkpoint](Module-Checkpoint) | Turns a road into a vehicle checkpoint where civilian traffic queues at a roadblock and players clear or detain each car, with contraband, runners and hostile crews to keep them honest. |