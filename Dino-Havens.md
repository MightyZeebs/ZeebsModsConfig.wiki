
# Haven Mod INI Overview
You do not need to set anything for the mod to work. Every key has a default. Only override what you want. The mod was made to be extremely customizable and compatible with other mod's items. 

## Where to put settings
Add sections in `GUS.ini` for each haven you placed. To find your GUS.ini go to steam, right click, "Browse Local Files" then go into 
`ShooterGame\Saved\Config\Windows\GameUserSettings.ini`

# Things to know
* There are two commands that might not be expected to be under reef section that are. `BasicFeedCost` for the new item crafting req and `DigRewards` for what is gathered with the pitchfork

## ini options Index

| Section | Link |
|:--|:--|
| Mudpit | [Mudpit](#mudpit-ini) |
| Anthill | [Anthill](#AntHill-ini) |
| Reef | [[Reef]] |
| Beaver Dam | [[Beaver Dam]]

# AntHill INI

### Section Name:

 [DinoHaven_AntHill]


| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to spawn a dino. | No | 10 | `Timer=300` Spawn a dino every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | SpoiledMeat:60, Honey:120 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| RewardItems | String | Rewards produced per `SpawnDino` killed by `worker dino`. | Yes | `None` Because ants already give generous CP from frog | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` Your worker dino would gather the normal CP,Chitin and meat as usual but also get 5 wood and 10 fiber |
| SpawnDinos | String | What dinos do you want the structure to spawn when activated | Yes | `FlyingAnt_Character_BP_C,Ant_Character_BP_C` (The ants) | `SpawnDinos=Dodo_Character_BP_C,Dilo_Character_BP_C` spawns dodos and dilos |
| WorkerDinos | String | What dinos do you want to get rewards when killing the `SpawnDinos` | Yes | `Toad_Character_BP_C` (Frog) | `WorkerDinos=Toad_Character_BP_C,Raptor_Character_BP_C` If a tamed Frog or Raptor killed a `SpawnDino` they would get the `RewardItem(s)` |
| MaxSpawns | Number | How many `SpawnDinos` can be withing the radius before the Haven stops Spawning them | No | 5 | `MaxSpawns=10` Allows 10 `SpawnDinos` to be within range before it stops spawning them |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |

# Mudpit INI

### Section Name:

 [DinoHaven_Mudpit]

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 10 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | Fiber:10 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| RewardItems | String | Rewards produced per event. | Yes | unspecified | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 200 | `MaxOutput:25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |

# Beaver Dam INI

### Section Name:

 [DinoHaven_BeaverDam]

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 10 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes |Clay:15 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| RewardItems | String | Rewards produced per event. | Yes | 97% wood, 1% Rare flower, Rare Mushroom and Cement Paste | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | 500 | `MaxOutput:25` Would limit item generations after any item hits 25 |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |