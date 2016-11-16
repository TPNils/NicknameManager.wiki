# Commands and their permissions

## Player commands
### /IAcceptTheNicknameRule
> nickmanager.player.generic

If a player has read the rules with [/nick rules](#nick-rules) they can accept them. Once they have accepted the rules, they will have access to all of the player commands. This command is useless if you disabled that players need to accept the rules in the config.

###/nick rules
`/nick rules`
> nickmanager.player.generic

The player will see the rules as specified in your message config. This command is useless if you disabled that players need to accept the rules in the config.

###/nick set
`/nick set \<nickname>`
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
> nickmanager.player.generic

Allows a player to preview the nickname they want to use and does NOT use a token. The nickname needs to pass the same conditions as [/nick set](#nick set)

###/nick reset
`/nick reset`
> nickmanager.player.generic

Allows a player to reset their nickname which dos NOT cost a token.

###/nick format
`/nick format`
> nickmanager.player.generic

Displays all possible colours or styles for a nickname.

###/nick check
`/nick check`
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