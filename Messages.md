# In progress...
## Messages

The Messages part contains almost every message the Plugin uses. There are variables using this format %VALUE%.<br/>**Changing them could lead to errors!**

#### Example:     
`OfflinePlayer: '&7%TARGET% &cis not Online!'`
<br/>
<br/>The `OfflinePlayer:` part is the path of the message - This message will be sent, when a player argument contains an invalid name. For example: `/spectate xyz`
<br/>The `%TARGET%` is the variable which will be replaced by the name the sender of a command provided, in this case it would be xyz.