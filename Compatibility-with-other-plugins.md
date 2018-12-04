# Table of Contents
* [Bukkit](#bukkit)
* [Essentials](#essentials)
* [Sponge](#sponge)
* [Nucleus](#nucleus)

# Bukkit
## Essentials
In the config of essentials, set `change-displayname` to `false`

# Sponge
## Nucleus
Github: https://github.com/NucleusPowered/Nucleus/releases

You will need to disable the nickname module in the `main.conf`

```
modules {
  ...
  nickname=DISABLED
  ...
}
```

You will also need to disable the nickname commands in the `commands.conf`

``` 
delnick {
  enabled=false
}
...
nick {
  enabled=false
}
```

Confirmed with the underlaying setup

* PEX -> with rank prefixes

## Ultimate chat
Github: https://github.com/FabioZumbi12/UltimateChat  
Sponge ore: https://ore.spongepowered.org/FabioZumbi12/UltimateChat

Use the `{Nickname}` tag to supply the nickname. If no nickname is set, provide the player name.