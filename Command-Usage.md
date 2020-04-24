# **Overview**
For an easy permissions setup, you can use the respected command's package permission.
### Common
> safetrade.common.*

* `/safetrade <player>`
* `/safetrade open`
* `/safetrade storage`

### Admin
> safetrade.admin.*

* `/safetrade end <player>`
* `/safetrade view <player>`
* `/safetrade storage <player>`
* `/safetrade storage <user> <add | clear | list>`
* `/safetrade logs <user> [other user]`
* `/safetrade reload`

# **In-Depth**
## Common
### `/safetrade <player>`
> safetrade.common.trade

Request a trade with the target player.

### `/safetrade open`
> safetrade.common.open

Opens your paused trade.

## Admin
### `/safetrade end <player>`
> safetrade.admin.end

Forcefully end a player's trade without it executing.
### `/safetrade view <player>`
> safetrade.admin.view

View another player's SafeTrade.  
**You are not able to manipulate anything**
### `/safetrade storage <user> <add | clear | list>`
> safetrade.admin.storage

Manipulate an online or offline player's storage.  
**Currently doesn't support the adding of Pokemon or Commands**
### `/safetrade logs <user> [other user]`
> safetrade.admin.logs

List and manipulate a player's trade logs.  
Inputting a second user will return the logs of the trades between the two players.  
Forcefully end a player's trade without it executing
### `/safetrade reload`
> safetrade.admin.reload

Reloads the config.