# Table of Contents
* [Commands and their permissions](commands-and-their-permissions)
    * [Player commands](#player-commands)
    * [Admin/Moderator commands](#adminmoderator-commands)

# Commands and their permissions

## Player commands
Aliases
* /nick
* /nickname

### /IAcceptTheNicknameRule
`/IAcceptTheNicknameRule`
> nickmanager.player.generic

If a player has read the rules with [/nick rules](#nick-rules) they can accept them. Once they have accepted the rules, they will have access to all of the player commands. This command is useless if you disabled that players need to accept the rules in the config.

###/nick rules
`/nick rules`
> nickmanager.player.generic

The player will see the rules as specified in your message config. This command is useless if you disabled that players need to accept the rules in the config.

###/nick set
`/nick set <nickname>`  
`/nick change <nickname>`
> nickmanager.player.generic

Allows a player to change their nickname at the cost of 1 nickname token. Nicknames are subjected some conditions they need to pass. 

* You need to have atleast 1 token
* The command is not on cooldown
* It does not match any of the blacklist entries
* It does not have to many colours / styles
* The player has permission to use any of the used colours / styles
* The nickname is not to long

###/nick preview
`/nick preview <nickname>`  
`/nick test <nickname>`
> nickmanager.player.generic

Allows a player to preview the nickname they want to use and does NOT use a token. The nickname needs to pass the same conditions as [/nick set](#nick-set)

###/nick reset
`/nick reset`
> nickmanager.player.generic

Allows a player to reset their nickname which dos NOT cost a token.

###/nick format
`/nick format`  
`/nick colo(u)r(s)`  
`/nick style(s)`
> nickmanager.player.generic

Displays all possible colours or styles for a nickname.

###/nick check
`/nick check`  
`/nick info`
> nickmanager.player.generic

Shows the player how many remaining tokens they have.

###/nick realname
`/nick realname <player's nickname>`
> nickmanager.player.generic

Gives the first 10 players that match the nickname you are looking for. This will also search for offline players and does not cause lag for the server.

###/nick unlock
`/nick unlock`
> nickmanager.player.generic

Gives the first 10 players that match the nickname you are looking for. This will also search for offline players and does not cause lag for the server.

## Admin/Moderator commands
Aliases
* /adminnickname
* /adminnick
* /admnick

###/admnick check
`/admnick check <player>`  
`/admnick see <player>`  
`/admnick info <player>`
> nickmanager.admin.check

See information about the player like active nickname, past nicknames, tokens remaining and uuid.

###/admnick give
`/admnick give <player> <amount>`
> nickmanager.admin.give

Give the player nickname tokens. The amound can be a negative amount to take awake tokens.  
WARNING: This can result in a negative amount of tokens! It is recommended to use (/admnick reset tokens)[admnick-reset-nick]

###/admnick set
`/admnick set <player> <nickname>`  
`/admnick change <player> <nickname>`
> nickmanager.admin.set

Set the nickname of a player to the nickname you choice. Does NOT use a nickname token. Nicknames are subjected some conditions they need to pass. Bypassing permissions will be checked of the player/server who executes the command

* It does not match any of the blacklist entries
* It does not have to many colours / styles
* The player has permission to use any of the used colours / styles
* The nickname is not to long

###/admnick reset cooldown
`/admnick reset cooldown <player>`
> nickmanager.admin.reset

Reset the cooldown of the player to change their nickname.

###/admnick reset nick
`/admnick reset nick <player>`  
`/admnick reset nickname <player>`
> nickmanager.admin.reset

Reset the nickname of that player.

###/admnick reset rules
`/admnick reset rules <player>`  
`/admnick reset accepted-rules <player>`
> nickmanager.admin.reset

Force a player to accept the rules.

###/admnick reset tokens
`/admnick reset tokens <player>`  
`/admnick reset token <player>`
> nickmanager.admin.reset

Reset the nickname tokens of the player.