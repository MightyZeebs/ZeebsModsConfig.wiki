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


## ini options Index

| Section | Link |
|:--|:--|
| Mudpit | [[Mudpit]] |
| Anthill | [[Anthill]] |
| Reef | [[Reef]] |
| Beaver Dam | [[Beaver Dam]]