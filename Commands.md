## An overview about any `command`
### Here you can find any command of this plugin, including a description for parameters and a short description what this command is supposed to do. 
_**If anything is unclear please let me know!**_
***

### The default command is `/spectate`. You can always replace the `/spectate` by `/spec`!

Note: Parameters in Brackets `[]` are optional, Parameters in Chevrons `<>` are required!

* [`/spectate [Player]`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectate-player)
* [`/spectatecycle start <interval> [random|alphabetical]`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatecycle-start-interval-randomalphabetical)
* [`/spectatecycle stop [Player]`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatecycle-stop-player)
* [`/spectatehere`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatehere)
* [`/spectatelist`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatelist)
* [`/spectatereload`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatereload)
* [`/unspectate [Player|*] [true|false]`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#unspectate-player-truefalse)

***

### /spectate [Player]
**Description:**<br/>This command allows you to enter or leave spectator mode.

#### Parameters: 
  - `[Player]` » spectate a specific player and join his view
  - This can now also be `-armorstand` - **ONLY WORKING IN SPECTATOR MODE**
    - Armorstands next to the player will be hidden
    - Requires config to be correct + permissions

#### Aliases: 
  - `/spec [Player]`

#### Permissions:
  - [`spectator.commands.spectate`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
  - [`spectator.commands.spectateothers`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
  - [`spectator.commands.spectatechangeothers`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
---
### /spectatecycle start \<interval> [random|alphabetical]
**Description:**<br/>This command allows you to cycle through all players

#### Parameters:
  - `<interval>` » The interval to switch between players during cycle
  - `[random|alphabetical]` » The order of the cycle, default is random 
---
### /spectatecycle stop [Player]
**Description:**<br/>This command allows you to stop a running cycle

#### Parameters:
  - `[Player]` » The Player whose cycle should be stopped, else own cycle

#### Aliases: 
  - `/speccycle`

#### Permissions:
  - [`spectator.commands.spectatecycle`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
---
### /spectatehere
**Description:**<br/>This command allows you to enter or leave spectator mode *at your current position*

#### Parameters: /

#### Aliases: 
  - `/spechere`
  - `/spech`

#### Permissions:
  - [`spectator.commands.spectatehere`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
---
### /spectatelist
**Description:**<br/>This command will list all active spectators. 
- Parameters: /
- Aliases: 
  - `/speclist`
- Permissions:
  - [`spectator.commands.spectatelist`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
---
### /spectatereload
**Description:**<br/>This command will reload the config.yml. 

#### Parameters: /

#### Aliases: 
  - `/specreload`
  - `/specrl`
#### Permissions:
  - [`spectator.commands.spectatereload`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
---
### /unspectate [Player|*] [true|false]
**Description:**<br/>This command lets specific/all spectators leave spectator-mode

#### Parameters:
  - `[Player|*]` » unspectate a specific player, if missing or * it's meant for all active spectators!
  - `[true|false]` » When unspectating a player or all (with *), you can decide if he/they should unspectate at his/their current or saved location

#### Aliases: 
  - `/unspec`

#### Permissions:
  - [`spectator.commands.unspectate`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
