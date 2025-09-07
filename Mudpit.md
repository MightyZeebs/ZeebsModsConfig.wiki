# Mudpit INI

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| Timer | NumberInSeconds | How often in seconds you want the Haven to generate the reward item(s). | No | 10 | `Timer=300` Generates reward items every 300 seconds. |
| FuelItems | String:Number | Items required to power the haven. Each unit lasts the given seconds. | Yes | Fiber:10 | `FuelItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Thatch_C:2` Wood last 5 seconds, Thatch last 2 seconds |
| RewardItems | String | Rewards produced per event. | Yes | unspecified | `RewardItems=PrimalItemResource_Wood_C:5,PrimalItemResource_Fiber_C:10` |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |


## Worker
| Command | Scope | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|:--|
| WorkerDinos | Worker | DinoName_Character_C[,DinoName_Character_C,...] | Allowed worker dino classes. | Yes | unspecified | `WorkerDinos=Doedicurus_Character_BP_C,Ankylo_Character_BP_C` |
| MaxOutput | Worker | Qty | Max reward items stored before generation pauses. | No | unspecified | `MaxOutput=500` |
| InfiniteFood | Worker | 0 or 1 | Gives the worker dino unlimited food when true. | No | 0 | `InfiniteFood=1` |