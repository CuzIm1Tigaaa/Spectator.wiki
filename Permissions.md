## This is the page for the `Permissions` 
### Here you can find all permission-nodes of this plugin, including a description for parameters and a short description what this permission allows a player to do 
_**If anything is unclear please let me know!**_
***

#### `spectator.*`
**Description:**<br/>This permission grants access to **all** permissions of this plugin

**Children:**
  - [`spectator.commands.*`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorcommands)
  - [`spectator.bypass.*`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorbypass)
  - [`spectator.utils.*`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatorutils)
  - [`spectator.notify.update`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Permissions#spectatornotifyupdate)
---
#### `spectator.commands.*`
**Description:**<br/>This permission grants access to **all** commands of this plugin

**Children:**
- `spectator.commands.admin`
  - **Description**<br/>This permission grants access to following permissions
  - **Children**
    - `spectator.commands.spectatereload` 
      - Allows a Player to use the [`/specreload`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatereload) Command
    - `spectator.commands.unspectate` 
      - Allows a Player to use the [`/unspec`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#unspectate) Command
- `spectator.commands.spectate` 
   - Allows a Player to use the [`/spec`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectate-player) Command
- `spectator.commands.spectateothers` 
   - Allows a Player to use the [`/spec [Player]`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectate-player) Command
- `spectator.commands.spectatehere` 
   - Allows a Player to use the [`/spechere`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatehere)
- `spectator.commands.spectatelist` 
   - Allows a Player to use the [`/speclist`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatelist)
- `spectator.commands.spectatecycle.*` 
  - **Description**<br/>This permission grants access to following permissions
  - **Children**
    - `spectator.commands.spectatecycle.default` 
      - Allows a Player to use the [`/speccycle`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatecycle-startstop-) Command
    - `spectator.commands.spectatecycle.stopOthers` 
      - Allows a Player to use the [`/speccycle stop [Player]`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatecycle-startstop-) Command
    - `spectator.commands.spectatecycle.only` 
      - Allows a Player to use **only** the [`/speccycle`](https://github.com/CuzIm1Tigaaa/Spectator/wiki/Commands#spectatecycle-startstop-) Command
      - set this permission to false for a player/group, if you don't want it to affect these players/groups

---
#### `spectator.bypass.*`
**Description:**<br/>This permission grants access to **all** bypass permissions of this plugin

**Children:**
- `spectator.bypass.tablist`
  - Allows a Player to see hidden players in Spigot Tablist
- `spectator.bypass.spectated`
  - Allows a Player not to get spectated by other spectators (Exception: next permission!)
- `spectator.bypass.spectateall`
  - Allows a Player to spectate players with previous permission
- `spectator.bypass.notify`
  - Allows a Player to not sent a notification to players

---
#### `spectator.utils.*`
**Description:**<br/>This permission grants access to **all** utility permissions of this plugin

**Children:**
- `spectator.utils.openenderchest`
  - Allows a Player to see opened enderchest by other Players during spectating
- `spectator.utils.opencontainers`
  - Allows a Player to see opened containers by other Players during spectating
- `spectator.utils.mirrorinventory`
  - Allows a Player to see the Inventory of other Players during spectating
- `spectator.utils.mirroreffects`
  - Allows a Player to see the Effects of other Players during spectating
- `spectator.utils.hidetab`
  - Allows a Player to be hidden in the Spigot Tablist

---
#### `spectator.notify.update`
**Description:**<br/>Permission to get an alert when an update is available