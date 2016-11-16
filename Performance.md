# Table of Content
* [Summary](#summary)
* [Performance tester](#performance-tester)
* [MySQL](#mysql)
* [JSON](#json)

# Summary
Choosing the correct storage method is more important than you may think. The nickname manager has been optimized as best as possible to handle saving and loading the nickname data. Please choose carefully which option you will pick.

# Performance tester
[Download](https://github.com/spyproof/NicknameManager/releases) the performance tester that is the same version as the plugin version you will/are using.This tool will allow you to test the performace of the different storage types on your system.

## How to use it
Open commandprompt / console / terminal and go to the folder where you saved the file.  
Then use  
`java -jar <filename> <database host> <database port> <database name> <database user> <database password> <json folder>`  
**Empty password example:**  
`java -jar <filename> 127.0.0.1 3306 nickname root "" E:\\tmp`  
**Regular example:**  
`java -jar <filename> 127.0.0.1 3306 nickname root "Password With Spaces" E:\\tmp`

## Results on a Hybrid SSHD
The performance test will save 100+ players instantly, this will never happen in reallity. 

### MySQL
* Initializing: 1s 400ms
* Creating and saving 100 players: ~50ms
* Creating and updating 10 players: ~ 1ms
* Saving all the queued players -> 15s 500ms
* Getting 1 player by UUID -> ~13ms
* Getting 1 player by name -> ~3ms
* Getting 1 player by nickname -> ~2ms


### JSON
* Initializing: 6s 800ms
* Creating and saving 100 players: ~60ms
* Creating and updating 10 players: ~ 6ms
* Saving all the queued players -> Everything is already saved -> 0s
* Getting 1 player by UUID -> ~1ms
* Getting 1 player by name -> ~1ms
* Getting 1 player by nickname -> ~5ms

# MySQL
## Pros
* It's a database and can easly sync the nicknames with other server. This includes between bukkit and sponge servers!
* If you are familiar with MySQL you can easly make bulk edits.
* Can be placed on a remote server.

## Cons
* No real cons -> Read the notes

## Notes
Saving a player to a database can last as long as 100-200 milliseconds on regular hard drives (faster on SSDs but still way to slow). 1 tick = 50 milliseconds. This would mean that saving a player can drain 4 tps from your server.  In order to fix this saving players will be queued in a background task. If there is still a queue when the server shuts down, who will probablly only have 1 or 2 players in most cases, the server will not be able to stop untill everything is saved propperly. 

# JSON
## Pros
* Faster
* Everyone can manually edit a player file

## Cons
* Needs to be on the same machine
* Does not allow syncing with other servers
* Basically impossible to do manual bulk edits on a larger player base