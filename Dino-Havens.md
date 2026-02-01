
# Haven Mod INI Overview
You do not need to set anything for the mod to work. Every key has a default. Only override what you want. The mod was made to be extremely customizable and compatible with other mod's items. 

## Where to put settings
Add sections in `GUS.ini` for each haven you placed. To find your GUS.ini go to steam, right click, "Browse Local Files" then go into 
`ShooterGame\Saved\Config\Windows\GameUserSettings.ini`

# Things to know
* There are two main types of structures. 
1.  Spawner structures that when fueled/activated will spawn dinos and give rewards when they are killed. 
2. Worker Stations that when the correct dino is working the structure while its activate will generate rewards inside of it. 

## Structures available

| Section | Link |
|:--|:--|
| Anthill | [Anthill](#AntHill) |
| Mudpit | [Mudpit](#mudpit) |
| Beaver Dam | [Beaver Dam](#beaver-dam) |
| Reef | [Reef](#Reef) |
| Dodo Nest | [Dodo Nest](#Dodo-Nest) |
| Dodo Coop | [Dodo Coop](#Dodo-Coop) |
| Dimetrodon Nest | [Dimetrodon Nest](#Dimetrodon-Nest) |
| Pachy Nest | [Pachy Nest](#Pachy-Nest) |


# AntHill
## ini Section Name:
 `[DinoHaven_AntHill]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to spawn a dino. | No | 10 | `Timer=300` Spawn a dino every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | SpoiledMeat:60, Honey:120 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| RewardItems | String | Rewards produced per `SpawnDino` killed by `worker dino`. | Yes | `None` Because ants already give generous CP from frog | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` Your worker dino would gather the normal CP,Chitin and meat as usual but also get 5 wood and 10 fiber |
| SpawnDinos | String | What dinos do you want the structure to spawn when activated | Yes | `FlyingAnt_Character_BP_C,Ant_Character_BP_C` (The ants) | `SpawnDinos=Dodo_Character_BP_C,Dilo_Character_BP_C` spawns dodos and dilos |
| WorkerDinos | String | What dinos do you want to get rewards when killing the `SpawnDinos` | Yes | `Toad_Character_BP_C` (Frog) | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor killed a `SpawnDino` they would get the `RewardItem(s)` |
| MaxSpawns | Number | How many `SpawnDinos` can be withing the radius before the Haven stops Spawning them | No | 5 | `MaxSpawns=10` Allows 10 `SpawnDinos` to be within range before it stops spawning them |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |


### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| Ant Hill | PrimalItemStructure_ZDH_AntHill | EngramEntry_ZDH_AntHill | cheat giveitem "/Zeebs_Dino_Havens/AntHill/PrimalItemStructure_ZDH_AntHill.PrimalItemStructure_ZDH_AntHill" 1 0 0 false |

# Mudpit

## ini Section Name:

 `[DinoHaven_Mudpit]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 10 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | Fiber:10 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| WorkerDinos | String | What dinos can work the station allowing it to activate | Yes | `Daeodon_Character_BP_C` | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor was nearby the structure would activate and generate `RewardItem(s)` |
| RewardItems | String | Rewards produced per event. | Yes | unspecified | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 200 | `MaxOutput=25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
| InventorySize | Number | The number of slots for the inventory. | No | `75` | `InventorySize=500` |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |

### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| Mud Pit | PrimalItemStructure_ZDH_Mudpit | EngramEntry_ZDH_Mudpit | cheat giveitem "/Zeebs_Dino_Havens/MudPit/PrimalItemStructure_ZDH_Mudpit.PrimalItemStructure_ZDH_Mudpit" 1 0 0 false |

# Beaver Dam

## ini Section Name:

 `[DinoHaven_BeaverDam]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 10 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes |Clay:15 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| WorkerDinos | String | What dinos can work the station allowing it to activate | Yes | `Beaver_Character_BP_C` | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor was nearby the structure would activate and generate `RewardItem(s)` |
| RewardItems | String | Rewards produced per event. | Yes | 97% wood, 1% Rare flower, Rare Mushroom and Cement Paste | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 500 | `MaxOutput=25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
| InventorySize | Number | The number of slots for the inventory. | No | `75` | `InventorySize=500` |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |

### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| Beaver Dam | PrimalItemStructure_ZDH_BeaverDam | EngramEntry_ZDH_BeaverDam | cheat giveitem "/Zeebs_Dino_Havens/BeaverDam/PrimalItemStructure_ZDH_BeaverDam.PrimalItemStructure_ZDH_BeaverDam" 1 0 0 false |

# Reef
## Things to know
*  Soil, worms and pitchfork are all new items that are in the default for some categories
* The size of the fish in filled fish baskets boost the QTY of the reward Item. So for 5 pearls each kill, if you have a 2x size fish itll be 10 each kill

### ini Section Name:

 `[DinoHaven_Reef]`

| Command | Value | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | Number | How often in seconds you want the Haven to spawn a dino. | No | `25 Seconds` | `Timer=300` Spawn a dino every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | `FishFeed:180` | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| RewardItems | String | Rewards produced per `SpawnDino` killed by `worker dino`. | Yes | `SilicaPearls:5` | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` Your worker dino would gather the normal fish drops as usual but also get 5 wood and 10 fiber |
| SpawnDinos | String | What dinos do you want the structure to spawn when activated | Yes | `Salmon, and Coel` | `SpawnDinos=Dodo_Character_BP_C,Dilo_Character_BP_C` spawns dodos and dilos |
| WorkerDinos | String | What dinos do you want to get rewards when killing the `SpawnDinos` | Yes | `Otter` | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor killed a `SpawnDino` they would get the `RewardItem(s)` |
| MaxSpawns | Number | How many `SpawnDinos` can be withing the radius before the Haven stops Spawning them | No | `5` | `MaxSapwns=10` Allows 10 `SpawnDinos` to be within range before it stops spawning them |
| ---- | --- | ----------- | -- | --- | ------- |
| BasicFeedCost | String | What Item(s) you want the Fish Feed to need for crafting. | Yes | `Worms:10 Honey:5` | `BasicFeedCost=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` Basic Fish feed would be crafted using 5 wood and 10 fiber |
| DigRewards | String | What Item(s) you want the pitchfork to gather when used on the ground. | Yes | Random Amount Up to `10 Soil` and `4 Worms` | `DigRewards=PrimalItemResource_Wood_C:1,PrimalItemResource_Fiber_C:25` The pitchfork would now gather up to 1 wood and up to 25 Fiber randomly each time |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |

### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| Artificial Reef | PrimalItemStructure_ZDH_Reef | EngramEntry_ZDH_Reef | cheat giveitem "/Zeebs_Dino_Havens/CoralReef/PrimalItemStructure_ZDH_Reef.PrimalItemStructure_ZDH_Reef" 1 0 0 false |
| Primitive Pitchfork | PrimalItem_WeaponPitchfork | EngramEntry_WormDigger | cheat giveitem "/Zeebs_Dino_Havens/CoralReef/Pitchfork/Weap/PrimalItem_WeaponPitchfork.PrimalItem_WeaponPitchfork" 1 0 0 false |
| Worm | PrimalItemConsumable_Worms | N/A | cheat giveitem "/Zeebs_Dino_Havens/CoralReef/Pitchfork/GatherableResources/Worm/PrimalItemConsumable_Worms.PrimalItemConsumable_Worms" 1 0 0 false |
| Soil | PrimalItemResource_Soil | N/A | cheat giveitem "/Zeebs_Dino_Havens/CoralReef/Pitchfork/GatherableResources/Soil/PrimalItemResource_Soil.PrimalItemResource_Soil" 1 0 0 false |

# Dodo Nest
## Things to know
*  Will only work on Extra Small and Small Eggs
* Increased incubation while inside up until less than 1% is left. 
* Provides insulation nearby the structure to continue to incubate eggs not in inventory. Goal is to get them low inside and then drop to hatch.  

### ini Section Name:

 `[DinoHaven_SmallNest]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 60 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes |Fiber:10 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| WorkerDinos | String | What dinos can work the station allowing it to activate | Yes | `Dodo_Character_BP_C` | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor was nearby the structure would activate and generate `RewardItem(s)` |
| RewardItems | String | Rewards produced per event. | Yes | N/A | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 200 | `MaxOutput=25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
| ---- | --- | ----------- | -- | --- | ------- |
| HatchSpeed | Number | A multiplication of how much faster you want incubation to be in the nest | No | `3` | `HatchSpeed=10000` Incubation would be 10000x faster |
| AnyEgg | Bool | Allow the nest to work for any egg | No | `0` False | `AnyEgg=1` You could put any egg in or near this egg to incubate it |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |

### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| DodoNest | PrimalItemStructure_ZDH_Nest | EngramEntry_ZDH_Nest | cheat giveitem "/Zeebs_Dino_Havens/Incubator/DodoNest/PrimalItemStructure_ZDH_Nest.PrimalItemStructure_ZDH_Nest" 1 0 0 false |

# Dodo Coop
## Things to know
*  Will only work on Extra Small and Small Eggs
*  Will only incubate a number of eggs equal to the number of dodos in the coop's nest (up to 6)
*  Will multiply the reward QTY by the number of dodos in the coop's nest (up to 6)
* Increased incubation while inside up until less than 1% is left. 
* Provides insulation nearby the structure to continue to incubate eggs not in inventory. Goal is to get them low inside and then drop to hatch.  

### ini Section Name:

 `[DinoHaven_Coop]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 60 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | `PrimalItemConsumableSeed:5` | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| WorkerDinos | String | What dinos can work the station allowing it to activate | Yes | `Dodo_Character_BP_C` | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor was nearby the structure would activate and generate `RewardItem(s)` |
| RewardItems | String | Rewards produced per event. | Yes | 1 Dodo Egg per dodo (not fertilized) | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 200 | `MaxOutput=25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
|  | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |
| ---- | --- | ----------- | -- | --- | ------- |
| HartchSpeed | Number | A multiplication of how much faster you want incubation to be in the nest | No | `5` | `HartchSpeed=10000` Incubation would be 10000x faster |
| AnyEgg | Bool | Allow the nest to work for any egg | No | `0` False | `AnyEgg=1` You could put any egg in or near this egg to incubate it |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |

### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| DodoCoop | PrimalItemStructure_ZDH_DodoCoop | EngramEntry_ZDH_DodoCoop | cheat giveitem "/Zeebs_Dino_Havens/Incubator/DodoNest/Coop/PrimalItemStructure_ZDH_DodoCoop.PrimalItemStructure_ZDH_DodoCoop" 1 0 0 false |

# Dimetrodon Nest
## Things to know
*  Will only work on Medium and Large Eggs
*  has a smoke/light effect while active. 
* Increased incubation while inside up until less than 1% is left. 
* Provides insulation nearby the structure to continue to incubate eggs not in inventory. Goal is to get them low inside and then drop to hatch.  

### ini Section Name:

 `[DinoHaven_MediumNest]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 60 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes |SmallPoop:15,MedPoop:25,LrgPoop:40,MassivePoop:60 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| WorkerDinos | String | What dinos can work the station allowing it to activate | Yes | `Dimetro_Character_BP_C` | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor was nearby the structure would activate and generate `RewardItem(s)` |
| RewardItems | String | Rewards produced per event. | Yes | 0-5 Rare Mushrooms (RNG) | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 200 | `MaxOutput=25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
|  | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |
| ---- | --- | ----------- | -- | --- | ------- |
| HartchSpeed | Number | A multiplication of how much faster you want incubation to be in the nest | No | `7` | `HatchSpeed=10000` Incubation would be 10000x faster |
| AnyEgg | Bool | Allow the nest to work for any egg | No | `0` False | `AnyEgg=1` You could put any egg in or near this egg to incubate it |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |

### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| Medium Nest | PrimalItemStructure_ZDH_MediumNest | EngramEntry_MediumNest | cheat giveitem "/Zeebs_Dino_Havens/Incubator/DimetrodonNest/PrimalItemStructure_ZDH_MediumNest.PrimalItemStructure_ZDH_MediumNest" 1 0 0 false |

# Pachy Nest
## Things to know
*  Will only work on Large and Special eggs
*  has a pink fog and blue fireflies effect while active. 
* Increased incubation while inside up until less than 1% is left. 
* Provides insulation nearby the structure to continue to incubate eggs not in inventory. Goal is to get them low inside and then drop to hatch.  

### ini Section Name:

 `[DinoHaven_LargeNest]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 60 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | RareFlowers:30 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| WorkerDinos | String | What dinos can work the station allowing it to activate | Yes | `Pachyrhino_Character_BP_C` | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor was nearby the structure would activate and generate `RewardItem(s)` |
| RewardItems | String | Rewards produced per event. | Yes | 0-1 Ammonite Blood (RNG) | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 30 | `MaxOutput=25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
|  | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |
| ---- | --- | ----------- | -- | --- | ------- |
| HatchSpeed | Number | A multiplication of how much faster you want incubation to be in the nest | No | `7` | `HartchSpeed=10000` Incubation would be 10000x faster |
| AnyEgg | Bool | Allow the nest to work for any egg | No | `0` False | `AnyEgg=1` You could put any egg in or near this egg to incubate it |
| ---- | --- | ----------- | -- | --- | ------- |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | `0` | `DebugMode=1` |

### Item Class Name, Engram, and Spawn Command

| Item | Class Name | Engram | Spawn Command |
|:--|:-- |:-- |:--|
| LargeNest | PrimalItemStructure_ZDH_LargeNest | EngramEntry_ZDH_LargeNest |cheat giveitem "/Zeebs_Dino_Havens/Incubator/PachyNest/PrimalItemStructure_ZDH_LargeNest.PrimalItemStructure_ZDH_LargeNest" 1 0 0 false |
