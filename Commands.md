This page provides a detailed reference for all commands available in ElytraEssentials. The base command is `/ee`.

### Index
* [General Commands](https://github.com/bruno-medeiros1/elytra-essentials/wiki/Commands#general-commands)
* [GUI Commands](https://github.com/bruno-medeiros1/elytra-essentials/wiki/Commands#gui-commands)
* [Statistics & Leaderboards Commands](https://github.com/bruno-medeiros1/elytra-essentials/wiki/Commands#statistics--leaderboards-commands)
* [Armored Elytra Commands](https://github.com/bruno-medeiros1/elytra-essentials/wiki/Commands#armored-elytra-commands)
* [Tandem Flight Commands](https://github.com/bruno-medeiros1/elytra-essentials/wiki/Commands#tandem-flight-commands)
* [Database Commands](https://github.com/bruno-medeiros1/elytra-essentials/wiki/Commands#database-commands)


***


### General Commands
`/ee help [page]`

Description: Displays a paginated and interactive list of all available plugin commands.
- Permission: `elytraessentials.command.help`
- Default: All players
- Argument(s):
  - `<page>` (Optional): The page number of the help menu you want to view.

Example:
```
/ee help 2
```

`/ee reload`

Description: Reloads all plugin configurations, including config.yml, messages.yml, shop.yml, and achievements.yml.
- Permission: `elytraessentials.command.reload`
- Default: OP only

***


### GUI Commands
`/ee shop`

Description: Opens the GUI shop where players can purchase cosmetic trail effects.
- Permission: `elytraessentials.command.shop`
- Default: All players

`/ee achievements`

Description: Opens the GUI where players can view all available achievements and track their progress.
- Permission: `elytraessentials.command.achievements`
- Default: All players

`/ee effects`

Description: Opens a GUI displaying all the cosmetic effects the player currently owns.
- Permission: `elytraessentials.command.effects`
- Default: All players

`/ee forge`

Description: Opens the forge GUI, allowing players to fuse a chestplate with an elytra to create an Armored Elytra.
- Permission: `elytraessentials.command.forge`
- Default: OP only

***


### Flight Time Commands
`/ee ft set <player> <seconds>`

Description: Sets a player's total flight time to a specific amount.
- Permission: `elytraessentials.command.flighttime`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.
  - `<seconds>`: The amount of time in seconds.

Example:
```
/ee ft set Notch 3600
```

`/ee ft add <player> <seconds>`

Description: Adds a specified number of seconds to a player's flight time.
- Permission: `elytraessentials.command.flighttime`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.
  - `<seconds>`: The amount of time to add.

Example:
```
/ee ft add Notch 600
```

`/ee ft remove <player> <seconds>`

Description: Removes a specified number of seconds from a player's flight time.
- Permission: `elytraessentials.command.flighttime`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.
  - `<seconds>`: The amount of time to remove.

Example:
```
/ee ft remove Notch 120
```

`/ee ft clear <player>`

Description: Resets a player's flight time to zero.
- Permission: `elytraessentials.command.flighttime`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.

Example:
```
/ee ft clear Notch
```


***


### Statistics & Leaderboards Commands
`/ee stats [player]`

Description: Displays a detailed breakdown of your own or another player's flight statistics.
- Permission: 
  - `elytraessentials.command.stats`: All players
  - `elytraessentials.command.stats.others`: OP only
- Argument(s):
  - `<player>` (Optional): The name of the player whose stats you want to view.

Example:
```
/ee stats Notch
```

`/ee stats reset <player> --confirm`

Description: Permanently resets all flight statistics and data for a player. Requires a confirmation flag to prevent accidental use.
- Permission: `elytraessentials.command.stats.reset`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.
  - `--confirm`: A required flag to confirm the destructive action.

Example:
```
/ee stats reset Notch --confirm
```

`/ee top [category]`

Description: Displays an interactive menu of all leaderboards. If a category is specified, it shows the top 5 players for that statistic.
- Permission: `elytraessentials.command.top`
- Default: All players
- Argument(s):
  - `<category>` (Optional): The leaderboard to view. It can be `distance`, `time`, or the `longest`.

Example:
```
/ee top distance
```


***


### Armored Elytra Commands
`/ee armor`

Description: Shows the status and remaining durability of the armor plating on your currently equipped Armored Elytra.
- Permission: `elytraessentials.command.armor`
- Default: All players

`/ee armor repair`

Description: Repairs the armor plating of your equipped Armored Elytra, costing money and/or experience levels as defined in the config.
- Permission: `elytraessentials.command.repair`
- Default: All players


***


### Tandem Flight Commands
`/ee tandem invite <player>`

Description: Invites another player to be your passenger for a tandem flight.
- Permission: `elytraessentials.command.tandem.invite`
- Default: All players
- Argument(s):
  - `<player>`: The name of the player to invite.

Example:
```
/ee tandem invite Notch
```

`/ee tandem accept`

Description: Accepts a pending tandem flight invitation.
- Permission: `elytraessentials.command.tandem.accept`
- Default: All players

`/ee tandem leave`

Description: Dismounts you from the current tandem flight if you are a passenger.
- Permission: `elytraessentials.command.tandem.leave`
- Default: All players


***


Effects Commands
/ee effects clear

Description: Deactivates your currently selected cosmetic particle trail.
- Permission: `elytraessentials.command.effects.clear`
- Default: All players

`/ee effects give <player> <effect>`

Description: Gives a player permanent access to a specific cosmetic effect.
- Permission: `elytraessentials.command.effects.give`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.
  - `<effect>`: The key of the effect to give (e.g., `ARCANE_TRAIL`).

Example:
```
/ee effects give Notch ARCANE_TRAIL
```

`/ee effects remove <player> <effect>`

Description: Removes a cosmetic effect from a player.
- Permission:  `elytraessentials.command.effects.remove`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.
  - `<effect>`: The key of the effect to remove.

Example:
```
/ee effects remove Notch ARCANE_TRAIL
```

`/ee effects list <player>`

Description: Lists all the cosmetic effects a player has access to.
- Permission: `elytraessentials.command.effects.list`
- Default: OP only
- Argument(s):
  - `<player>`: The name of the target player.

Example:
```
/ee effects list Notch
```


***


### Database Commands

`/ee importdb <backup_filename> --confirm`

Description: Restores the SQLite database from a backup file. This is a destructive operation that kicks all players.
- Permission: `elytraessentials.command.importdb`
- Default: OP only
- Argument(s):
  - `<backup_filename>`: The name of the backup file (use tab-complete).
  - `--confirm`: A required flag to confirm the action.

Example:
```
/ee importdb backup_21-07-2025_10-30-00.db --confirm
```