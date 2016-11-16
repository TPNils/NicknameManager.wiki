Go to section
* [Hello](#hello)  
* [Hello World](#hello-world)
* [Another section](#new-section)    <-- it's called 'Another section' in this list but refers to 'New section'


## Hello
### Hello World
## New section

# Initial setup

## Table of Contents
* [Installation](#Installation)
* [Custom messages](#Custom-messages)
* [Config](#Config)

---
## Installation #
The first thing you should do is download and add the plugin to your server.

### Bukkit
* Download the latest bukkit plugin version from the [download page](https://github.com/spyproof/NicknameManager/releases).
* Upload the file to your server and place it in your plugin folder
* Start the server once to generate the default config and language files

### Sponge
* Download the latest sponge plugin version from the [download page](https://github.com/spyproof/NicknameManager/releases).
* Upload the file to your server and place it in your mods folder
* Start the server once to generate the default config and language files

## Custom messages ##
Every single message send to players can be found in a language file. You can change them to your likings.

Keep in mind that version 1.0.0 only supports english but may change in the future.

### Bukkit
There is a single language file `lang.yml`. The highest node (for example `english:`) will contain all the messages for that language. You can change the language in the config file. Make sure the spelling the exactly the same (capital sensitive) as it is in the lang.yml file.

### Sponge
There are multiple files in the `lang` folder. Each file (for example `english.conf`) will contain all the messages for that language. You can change the language in the config file. Make sure the spelling the exacly the same (capital senative) as the file in the lang folder minus the extension.

## Config
Down below you will find the default config layouts including explentation on what they do. Applying custom cooldowns is explained in the Command, features & permissions wiki page along side on how to bypass some config settings.  

### Bukkit default config
![Bukkit default config](http://i.imgur.com/b6QABTH.png)

### Sponge default config
![Sponge default config](http://i.imgur.com/zcIwVnx.png)