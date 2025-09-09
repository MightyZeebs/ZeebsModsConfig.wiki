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


## ini options Index

| Section | Link |
|:--|:--|
| Mudpit | [[Mudpit]] |
| Anthill | [[Anthill]] |
| Reef | [[Reef]] |
| Beaver Dam | [[Beaver Dam]]

