# In progress...
## config.yml

### ATM the config contains `10` adjustable settings. 

#### The first value `ConfigVersion` **MUST NOT** be changed! When there is an update for the config, the plugin will automatically creates a backup of your config and creates the new config.yml file. The current version is 4.

---

### 

`NotifyOnUpdate`
- Default Value: true
- Required Permission: `spectator.notify.update`
- Description: Notify players with following permission:
<br/>

`HidePlayersInTab`
- Default Value: true
- Required Permission: `spectator.utils.hidetab`
- Description: Hide spectators for player without following permission _spectator.bypass.tablist_
<br/>

`KickCyclingPlayers`
- Default Value: false
- Required Permission: `---`
- Description: Allows cycling players to be kicked
<br/>

`PlayerLocation`
- Default Value: true
- Required Permission: `---`
- Description: Should the Location of a Player be saved when executing /spec?
<br/>

`PlayerFlightMode`
- Default Value: true
- Required Permission: `---`
- Description: Should the FlightMode of a Player be saved when executing /spec?
<br/>

`TargetEffects`
- Default Value: true
- Required Permission: `spectator.utils.mirroreffects`
- Description: Should a Player get all effects his target currently has while spectating?
<br/>

`TargetInventory`
- Default Value: true
- Needed Permission: `spectator.utils.mirrorinventory`
- Description: Should a Player get all contents of his targets inventory while spectating?
<br/>

`OpenContainers`
- Default Value: true
- Needed Permission: `spectator.utils.opencontainers`
- Description: Should containers opened by a player also be opened for a spectator? Available types of containers:
  - BARREL; BLAST_FURNACE; BREWING_STAND; (TRAPPED-)CHEST; DISPENSER; DROPPER; FURNACE; HOPPER; SMOKER; SHULKER_BOX; LECTERN
<br/>

`OpenEnderchest`
- Default Value: false
- Needed Permission: `spectator.utils.openenderchest`
- Description: Should enderchests opened by a player also be opened for a spectator?
<br/>

`PauseWhenNoPlayers`
- Default Value: false
- Needed Permission: `---`
- Description: Should the Cycle be paused, when there are no players online? Otherwise, Cycle will be stopped