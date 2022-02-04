# In progress...
## config.yml

### ATM the config contains `11` adjustable settings. 

#### The first value `ConfigVersion` **MUST NOT** be changed! When there is an update for the config, the plugin will automatically creates a backup of your config and creates the new config.yml file. The current version is 4.

---

### 

`NotifyOnUpdate`
- Default Value: true
- Required Permission: `spectator.notify.update`
- Description: Notifies players when they join, if there is an update available
<br/>

`HidePlayersInTab`
- Default Value: true
- Required Permission: `spectator.utils.hidetab`
- Description: Hide spectators for player without following permission _spectator.bypass.tablist_
<br/>

`KickCyclingPlayers`
- Default Value: false
- Required Permission: `---`
- Description: Cycling players cannot be kicked by any other player
<br/>

`PlayerLocation`
- Default Value: true
- Required Permission: `---`
- Description: The players' location (where he executed /spec) will be saved
<br/>

`PlayerFlightMode`
- Default Value: true
- Required Permission: `---`
- Description: The players' flight mode will be saved - Requires `allow-flight` to true in `server.properties`!
<br/>

`TargetEffects`
- Default Value: true
- Required Permission: `spectator.utils.mirroreffects`
- Description: Get all effects your spectator target currently has
<br/>

`TargetInventory`
- Default Value: true
- Required Permission: `spectator.utils.mirrorinventory`
- Description: Adds all inventory content of your spectator target in your inventory
<br/>

`OpenContainers`
- Default Value: true
- Required Permission: `spectator.utils.opencontainers`
- Description: Allows spectators to see into containers their target opens. Only available for the following containers:
  - BARREL; BLAST_FURNACE; BREWING_STAND; (TRAPPED-)CHEST; DISPENSER; DROPPER; FURNACE; HOPPER; SMOKER; SHULKER_BOX; LECTERN
<br/>

`OpenEnderchest`
- Default Value: false
- Required Permission: `spectator.utils.openenderchest`
- Description: Allows spectators with the following permission to see into their target's enderchest
  - Only when the target opens a physically enderchest!
<br/>

`PauseWhenNoPlayers`
- Default Value: false
- Required Permission: `---`
- Description: The cycle gets paused if there are no longer any players online and will automatically restart
<br/>

`ShowBossBar`
- Default Value: false
- Required Permission: `---`
- Description: Shows a bossbar to cycling players with the name of the current target