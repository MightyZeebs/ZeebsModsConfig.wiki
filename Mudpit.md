# Mudpit INI

### Section Name:

 [DinoHavens_Anthill]

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 10 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | Fiber:10 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| RewardItems | String | Rewards produced per event. | Yes | unspecified | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| MaxOutput | Number | Max number of reward item in Haven before it quits generating them. | No | `PrimalItemResource_Clay_C:10 | `PrimalItemResource_Charcoal_C:25` Would generate 25 charcoal |
| InfiniteFood | Bool |Gives the worker dino infinite food. | No | 0 | `InfiniteFood=1` |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |


## ini options Index

| Section | Link |
|:--|:--|
| Mudpit | [[Mudpit]] |
| Anthill | [[Anthill]] |
| Reef | [[Reef]] |

