# Things to know
* You do not need to set anything for the mod to work. Every key has a default. Only override what you want. The mod was made to be extremely customizable and compatible with other mod's items. 

# Where to put settings
Add sections in `GUS.ini` for each haven you placed. To find your GUS.ini go to steam, right click, "Browse Local Files" then go into 
`ShooterGame\Saved\Config\Windows\GameUserSettings.ini`

# ini options
## Section Name
 `[DirtPlots]`

| Command | Value Format | Description | Multiple Allowed | Default | Example |
|:--|:--|:--|:--|:--|:--|
| ScarecrowRange | Number in UE units | (This can be changed in game via Radial wheel) The range for the greenuhouse effect and dino scare effect. | No | 1500 (Roughly 10 foundations) | `ScarecrowRange=3000` would double the default range to around 20 foundations |
| ScarecrowInterval | Number in Seconds | How often the scarecrow checks for new plots | no | 300(5 Minutes) | `ScarecrowInterval=600` doubles the scan interval to 10 minutes so it checks less often |
| MaxFleeWeight | Number | The limit on drag weight for dinos that can be scared by the scarecrow | No | 300 (Carno and smaller) | `MaxFleeWeight=1` Nothing would be scared as the max weight would always be lower than the dino. |
| FleeEndDelay | Number In Seconds | The seconds after a dino leaves the scarecrow range. | No | 5 | `FLeeEndDelay:30` Dinos would be scared and run an additional 30 seconds away after leaving the range. |
| DigAnywhere | Bool | Removes all the restrictions on where the pitchfork can 'dig'. Useful for modded maps that might not have materials set in a way that works nicely. | No | 0 | `DigAnywhere=1` You would be able to dig on concrete. |
| DebugMode | Bool | Verbose logging for troubleshooting. | No | 0 | `DebugMode=1` |

## Spawn commands and class names

| Item | Class Name | Spawn Command |
|:--|:--|:--|
| Scarecrow | PrimalItemStructure_Scarecorw_D | cheat giveitem "/DirtPlot/Scarecrow/PrimalItemStructure_Scarecrow_D.PrimalItemStructure_Scarecrow_D" 1 0 0 false | 
| Pitchfork | PrimalItem_WeaponPitchfork_Farmer | cheat giveitem "/DirtPlot/Tools/Pitchfork/Weap/PrimalItem_WeaponPitchfork_Farmer.PrimalItem_WeaponPitchfork_Farmer" 1 0 0 false |
| Large Dirt Crop Plot | PrimalItemStructure_CropPlot_Large_Child_Dirty | cheat giveitem "/DirtPlot/PrimalItemStructure_CropPlot_Large_Child_Dirty.PrimalItemStructure_CropPlot_Large_Child_Dirty" 1 0 0 false |
| Quarter Dirt Crop Plot | rimalItemStructure_CropPlot_Quarter_Dirty | cheat giveitem "/DirtPlot/SmallerPlots/PrimalItemStructure_CropPlot_Quarter_Dirty.PrimalItemStructure_CropPlot_Quarter_Dirty" 1 0 0 false |