## This is the page for the `Config.yml` 
### Here is a little guide for the config.yml file including short descriptions to important parts
_**If anything is unclear please let me know!**_
***

### The Config is split in two parts - The [`Config`](https://github.com/CuzIm1Tigaaa/Spectate/wiki/Config.yml#config) and the [`Messages`](https://github.com/CuzIm1Tigaaa/Spectate/wiki/Config.yml#messages).
---

### Config

The Config contains a section called `Settings`. These section contains 5 boolean values to edit:

- `HideInTab`
  - **Description:**<br/>Allows Spectators to be hidden in Spigot tablist
  - **Default Value:** true
- `MirrorInventory`
  - **Description:**<br/>Allows Spectators to view their current target's inventory
  - **Default Value:** true
- `SavePlayerLocation`
  - **Description:**<br/>Allows Player to be teleported back to their origin position when using `/spec`<br/>**Note:** if this is false, `/spec` & `/spechere` are the same when leaving spectator mode!
  - **Default Value:** true
- `SavePlayerFlightMode`
  - **Description:**<br/>Allows saving the current flightmode of a player until leaving spectator mode
  - **Default Value:** false
- `KickCyclingPlayer`
  - **Description:**<br/>Allows kicking cycling players
  - **Default Value:** false
---

### Messages

The Messages part contains almost every message the Plugin uses. There are variables using this format %VALUE%.<br/>**Changing them could lead to errors!**

#### Example:     
`Syntax: '&cThere''s a syntax error: %USAGE%'`
#### The `Syntax:` part is the path of the message - This message will be sent, when the player is using the wrong syntax of a command.<br/>
The `%USAGE%` is the variable which will be replaced by the correct syntax for this command.
