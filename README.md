# BlossomBack

BlossomBack is a Minecraft Fabric mod in the Blossom-series mods that provides /back command and utilities

## Table of contents

- [Dependencies](#dependencies)
- [Config](#config)
- [Commands & their permissions](#commands--their-permissions)
- [Translation keys](#translation-keys)

## Dependencies

* [BlossomLib](https://github.com/BlossomMods/BlossomLib)
* [fabric-permissions-api](https://github.com/lucko/fabric-permissions-api) / [LuckPerms](https://luckperms.net/) /
  etc. (Optional)

## Config

This mod's config file can be found at `config/BlossomMods/BlossomBack.json`, after running the server with
the mod at least once.

`back`: [TeleportProps](#teleportprops) - properties of /back  
`lastDeath`: [TeleportProps](#teleportprops) - properties of /lastdeath  
`separateCooldowns`: boolean - whether /back and /lastdeath use separate cooldown timers  
`persistBack`: boolean - whether /back should persist across server restarts  
`persistLastDeath`: boolean - whether /lastdeah should persist across server restarts

### TeleportProps

`enabled`: boolean - whether this is enabled  
`teleportation`: [TeleportationConfig](https://github.com/BlossomMods/BlossomLib/blob/main/README.md#teleportationconfig) -
teleportation settings  
`standStill`: int - (seconds), how long the player has to stand still before being teleported  
`cooldown`: int - (seconds), how long the player has to wait after teleporting using this command, before being able to
teleport again

## Commands & their permissions

- `/back` - teleport player to position before previous teleport  
  Permission: `blossom-back:back` (default: ALL)
- `/lastdeath` - teleport player to position where they died  
  Permission: `blossom-back:last-death` (default: ALL)

For migration from 26.3 or earlier to 26.4 or later, see [the migration guide](https://github.com/BlossomMods/BlossomLib/blob/2.7.0%2B26.4/NAMESPACES.md).
For use before 26.4, use the migration guide backwards.

## Translation keys

only keys with available arguments are shown, for full list, please see
[`src/main/resources/data/blossom/lang/en_us.json`](src/main/resources/data/blossom/lang/en_us.json)
