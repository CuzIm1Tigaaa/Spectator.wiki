## This is the page for the `Configurations` of this plugin 
### Here is a little guide for the config.yml and the messages.yml file, including short descriptions to important parts
_**If anything is unclear, please let me know!**_
***

### config.yml

#### The first value of the config is the version of the config. DO NOT CHANGE IT!
#### Current Version: 3
#### When I update the config, the plugin will make a backup of your config and create the new config.yml file. (There can only be one backup file, if there is another, it will be deleted!)

#### The next section is the `Settings` Section, it contains **3** values:

NotifyOnUpdate
- Default Value: true
- Needed Permission: `spectator.notify.update`
- Description: Notify players on join, if an update is available

HidePlayersInTab
- Default Value: true
- Needed Permission: `spectator.utils.hidetab`
- Description: Hide players who are in spectator mode in tab

KickCyclingPlayers
- Default Value: false
- Needed Permission: `---`
- Description: If false, cycling players cannot be kicked

#### Then there is the next section `Save`, this contains **2** values:

PlayerLocation
- Default Value: true
- Needed Permission: `---`
- Description: Save the location where the player executed /spec

PlayerFlightMode
- Default Value: true
- Needed Permission: `---`
- Description: Save the flymode of the player - flying has to be enabled

#### The next section is called `Mirror` and also contains **2** values:

TargetEffects
- Default Value: true
- Needed Permission: `---`
- Description: Mirror the effects, the spectator target has

TargetInventory
- Default Value: true
- Needed Permission: `---`
- Description: Mirror the inventory contents of the spectator target

#### The fourth section is called `Inventory` and also contains **2** values:

OpenContainers
- Default Value: true
- Needed Permission: `spectator.utils.opencontainers`
- Description: Opens containers, opened by a target for the spectating player(s)

OpenEnderchest
- Default Value: false
- Needed Permission: `spectator.utils.openenderchest`
- Description: Opens Enderchest, opened by a target for the spectating player(s)

#### The last section, `Cycle` only contains **1** value:

PauseWhenNoPlayers
- Default Value: false
- Needed Permission: `---`
- Description: The cycle will be stopped, if the value is false. Otherwise, the cycle will be paused, and it'll restart when there are players again


### Messages

The Messages part contains almost every message the Plugin uses. There are variables using this format %VALUE%.<br/>**Changing them could lead to errors!**

#### Example:     
`OfflinePlayer: '&7%TARGET% &cis not Online!'`
#### The `OfflinePlayer:` part is the path of the message - This message will be sent, when a player argument contains an invalid name.<br/>
The `%TARGET%` is the variable which will be replaced by the name the sender of a command provided.
