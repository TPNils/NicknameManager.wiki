# Table of Contents
* [Commands and their permissions](#commands-and-their-permissions)
    * [Player commands](#player-commands)
    * [Admin/Moderator commands](#adminmoderator-commands)
* [Permissions](#permissions)
    * [Player permissions](#player-permissions)
    * [Admin/Moderator permissions](#adminmoderator-permissions)
    * [Bypassing permissions](#bypassing-permissions)

---
# Commands and their permissions

## Player commands
Aliases
* /nick
* /nickname

### /IAcceptTheNicknameRule
`/IAcceptTheNicknameRule`
> nickmanager.player.generic

If a player has read the rules with [/nick rules](#nick-rules) they can accept them. Once they have accepted the rules, they will have access to all of the player commands. This command is useless when you disabled that players need to accept the rules in the config  or if the player can [bypass the rules](#bypassing-permissions).

### /nick rules
`/nick rules`
> nickmanager.player.generic

The player will see the rules as specified in your message config. This command is useless when you disabled that players need to accept the rules in the config or if the player can [bypass the rules](#bypassing-permissions).

### /nick set
`/nick set <nickname>`  
`/nick change <nickname>`
> nickmanager.player.generic

Allows a player to change their nickname at the cost of 1 nickname token. Nicknames are subjected some conditions they need to pass. Most of these checks can by [bypassed](#bypassing-permissions)

* You need to have atleast 1 token
* The command is not on cooldown
* It does not match any of the blacklist entries
* It does not have to many colours / styles
* The player has permission to use any of the used colours / styles
* The nickname is not to long (NOT BYPASSABLE)

### /nick preview
`/nick preview <nickname>`  
`/nick test <nickname>`
> nickmanager.player.generic

Allows a player to preview the nickname they want to use and does NOT use a token. The nickname needs to pass the same conditions as [/nick set](#nick-set)

### /nick reset
`/nick reset`
> nickmanager.player.generic

Allows a player to reset their nickname which does NOT cost a token.

### /nick format
`/nick format`  
`/nick colo(u)r(s)`  
`/nick style(s)`
> nickmanager.player.generic

Displays all possible colours or styles for a nickname.

### /nick check
`/nick check`  
`/nick info`
> nickmanager.player.generic

Shows the player how many remaining tokens they have.

### /nick realname
`/nick realname <player's nickname>`
> nickmanager.player.generic

Gives the first 10 players that match the nickname you are looking for. This will also search for offline players and does not cause lag for the server.

### /nick unlock
`/nick unlock`
> nickmanager.player.generic

Shows how to obrain nickname tokens. The message can be changed in the Language [Language files](https://github.com/spyproof/NicknameManager/wiki/Initial-setup#custom-messages).

## Admin/Moderator commands
Aliases
* /adminnickname
* /adminnick
* /admnick

### /admnick check
`/admnick check <player>`  
`/admnick see <player>`  
`/admnick info <player>`
> nickmanager.admin.check

See information about the player like active nickname, past nicknames, tokens remaining and uuid.

### /admnick give
`/admnick give <player> <amount>`
> nickmanager.admin.give

Give the player nickname tokens. The amound can be a negative amount to take awake tokens.  
WARNING: This can result in a negative amount of tokens! It is recommended to use (/admnick reset tokens)[admnick-reset-nick]

### /admnick set
`/admnick set <player> <nickname>`  
`/admnick change <player> <nickname>`
> nickmanager.admin.set

Set the nickname of a player to the nickname you choice. Does NOT use a nickname token. Nicknames are subjected some conditions they need to pass. [Bypassing permissions](#bypassing-permissions) will be checked of the player/server who executes the command.

* It does not match any of the blacklist entries
* It does not have to many colours / styles
* The player has permission to use any of the used colours / styles
* The nickname is not to long (NOT BYPASSABLE)

### /admnick reset cooldown
`/admnick reset cooldown <player>`
> nickmanager.admin.reset

Reset the cooldown of the player to change their nickname.

### /admnick reset nick
`/admnick reset nick <player>`  
`/admnick reset nickname <player>`
> nickmanager.admin.reset

Reset the nickname of that player.

### /admnick reset rules
`/admnick reset rules <player>`  
`/admnick reset accepted-rules <player>`
> nickmanager.admin.reset

Force a player to accept the rules.

### /admnick reset tokens
`/admnick reset tokens <player>`  
`/admnick reset token <player>`
> nickmanager.admin.reset

Reset the nickname tokens of the player.

---
# Permissions
A List of all the permissions and what they are used for

## Player permissions
It is suggested to give regular players these permissions, this is not mandatory though.

* nickmanager.player.generic
    * Gived access to all [player](#player-commands) commands
* nickmanager.colours.\<colour>
    * Gived access to use a specific chat colour in the nickname
    * nickmanager.colours.black
    * nickmanager.colours.dark_blue
    * nickmanager.colours.dark_green
    * nickmanager.colours.dark_aqua
    * nickmanager.colours.dark_red
    * nickmanager.colours.dark_purple
    * nickmanager.colours.gold
    * nickmanager.colours.gray
    * nickmanager.colours.dark_gray
    * nickmanager.colours.blue
    * nickmanager.colours.green
    * nickmanager.colours.aqua
    * nickmanager.colours.red
    * nickmanager.colours.light_purple
    * nickmanager.colours.yellow
    * nickmanager.colours.white
* nickmanager.style.\<style>
    * Gived access to use a specific chat style in the nickname
    * nickmanager.style.obfuscated
    * nickmanager.style.bold
    * nickmanager.style.strikethough
    * nickmanager.style.underline
    * nickmanager.style.italic
* nickmanager.cooldown.\<cooldown catagory>
    * Override the default cooldown by one specified in [the config](https://github.com/spyproof/NicknameManager/wiki/Initial-setup#config)
    * Example: nickmanager.style.vip

## Admin/Moderator permissions
Some staff ranks on your server might find these commands helpfulll

* nickmanager.admin.set
    * Give access to [/admnick set](#admnick-set)
* nickmanager.admin.give
    * Give access to [/admnick give](#admnick-give)
* nickmanager.admin.check
    * Give access to [/admnick check](#admnick-check)
* nickmanager.admin.reset
    * Give access to [/admnick reset cooldown](#admnick-reset-cooldown)
    * Give access to [/admnick reset nick](#admnick-reset-nick)
    * Give access to [/admnick reset rules](#admnick-reset-rules)
    * Give access to [/admnick reset tokens](#admnick-reset-tokens)

## Bypassing permissions
These permissions allows a player to bypass a security check.

* nickmanager.bypass.acceptrules
    * You no longer need to accept the rules
* nickmanager.bypass.nochangelimit
    * Nickname tokens be ignored and will not be consumed
* nickmanager.bypass.blacklist
    * The nickname will be allowed to ignore the blacklist which is specified in [the config](https://github.com/spyproof/NicknameManager/wiki/Initial-setup#config)
* nickmanager.bypass.cooldown
    * Bypass the cooldown to [change your own nickname](#nick-set)
* nickmanager.bypass.colorlimit
    * Bypass the amount of colours you are allowed to have in your nickname which is specified in [the config](https://github.com/spyproof/NicknameManager/wiki/Initial-setup#config)
    * You will still need the permission for the colour itself
* nickmanager.bypass.stylelimit
    * Bypass the amount of styles you are allowed to have in your nickname which is specified in [the config](https://github.com/spyproof/NicknameManager/wiki/Initial-setup#config)
    * You will still need the permission for the style itself