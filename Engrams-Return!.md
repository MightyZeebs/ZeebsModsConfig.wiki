# Engrams Return
### When to Use This Mod?
✅ Restoring Disabled Engrams – If another mod hides or removes specific engrams, you can bring them back without conflicts.
✅ Fixing Crafting Issues – Some mods remap crafting stations, or resources, making certain engrams inaccessible. Engram Return lets you remove unnecessary crafting prerequisites.
✅ Adding Engrams to Custom Workbenches – Integrate missing engrams blueprints into a custom crafting station.
✅ Identifying and Debugging Engram Issues – Built-in log commands help you track engram changes in your server.

## Where to put settings
Add sections in `GUS.ini` for each haven you placed. To find your GUS.ini go to steam, right click, "Browse Local Files" then go into 
`ShooterGame\Saved\Config\Windows\GameUserSettings.ini`

## ini options Index
### Section Name:

 [EnableEngrams]

| Command          | Value Format                                             | Description                                                                                                                               | Multiple Allowed           | Default   | Example                                                                          |
| :--------------- | :------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- | :------------------------- | :-------- | :------------------------------------------------------------------------------- |
| `Engrams`        | Comma-separated list of Engram Class Names             | Adds specified engrams back to the learnable list and automatically removes their original prerequisites.                                    | Yes (Comma-separated list) | None      | `Engrams=EngramEntry_DinoLeash_C,EngramEntry_Steampunk_GooGun_C`                   |
| `DisablePreReqs` | Comma-separated list of Engram Class Names             | Removes only the prerequisite engrams for the specified engram(s), allowing them to be learned without needing prior unlocks.              | Yes (Comma-separated list) | None      | `DisablePreReqs=EngramEntry_Crossbow_C`                                            |
| `Remaps`         | Comma-separated list of Item Class Names                 | Prevents the game/overhaul mods from remapping the specified item(s) to different items. Ensures the original item is obtained/craftable. | Yes (Comma-separated list) | None      | `Remaps=PrimalItemResource_Electronics_C`                                          |
| `EngramWorkbench`| Comma-separated list of Engram Class Names             | Adds the specified engrams to the crafting inventory of the mod's custom "Engram Workbench" structure. Useful for crafting removed items.   | Yes (Comma-separated list) | None      | `EngramWorkbench=EngramEntry_Wasteland_VehicleGarage_C,EngramEntry_DinoLeash_C`    |
| `OverrideUnlock` | Comma-separated list of Engram Class Names             | Immediately unlocks the specified engram(s) at Level 1 for all players, bypassing level requirements, costs, and boss fight prerequisites. | Yes (Comma-separated list) | None      | `OverrideUnlock=EngramEntry_TekReplicator_C`                                     |
| `ShowEngramList` | Boolean (`0` or `1`)                                   | Debug: If `1`, prints a list of all available engrams to the server log/console on startup. Useful for finding class names.             | No                         | `0` (Off) | `ShowEngramList=1`                                                               |
| `ShowRemaps`     | Boolean (`0` or `1`)                                   | Debug: If `1`, prints a list of all active item remaps detected by the game to the server log/console on startup.                           | No                         | `0` (Off) | `ShowRemaps=1`                                                                   |
| `ShowRemoved`    | Boolean (`0` or `1`)                                   | Debug: If `1`, prints a list of engrams detected as removed/hidden by the game/mods to the server log/console on startup.                 | No                         | `0` (Off) | `ShowRemoved=1`                                                                  |
| `ShowAll`        | Boolean (`0` or `1`)                                   | Debug: If `1`, enables all other `Show...` debug options (`ShowEngramList`, `ShowRemaps`, `ShowRemoved`).                                   | No                         | `0` (Off) | `ShowAll=1`                                                                      |