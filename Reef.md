# Reef INI

# Things to know
*  Soil, worms and pitchfork are all new items that are in the default for some categories
* The size of the fish in filled fish baskets boost the QTY of the reward Item. So for 5 pearls each kill, if you have a 2x size fish itll be 10 each kill




### Section Name:

 [DinoHaven_Reef]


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


## ini options Index

| Section | Link |
|:--|:--|
| Mudpit | [[Mudpit]] |
| Anthill | [[Anthill]] |
| Reef | [[Reef]] |
| Beaver Dam | [[Beaver Dam]]