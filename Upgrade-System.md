The Elytra Upgrade Station (`/ee upgrade`) allows players to permanently enhance their Armored Elytras, turning them into powerful, endgame items. Upgrades are applied directly to the item via NBT, meaning a fully upgraded elytra is a valuable and tradable piece of gear.
There are 7 unique upgrade paths, each with multiple levels. The cost and stats for each level are configurable.

To access the station, a player must be wearing the specific Armored Elytra they wish to upgrade. 

### Index
- [Max Velocity](https://github.com/bruno-medeiros1/elytra-essentials/wiki/UpgradeSystem#max-velocity)
- [Flight Efficiency](https://github.com/bruno-medeiros1/elytra-essentials/wiki/UpgradeSystem#flight-efficiency)
- [Boost Power](https://github.com/bruno-medeiros1/elytra-essentials/wiki/UpgradeSystem#boost-power)
- [Armor Durability](https://github.com/bruno-medeiros1/elytra-essentials/wiki/UpgradeSystem#armor-durability)
- [Kinetic Resistance](https://github.com/bruno-medeiros1/elytra-essentials/wiki/UpgradeSystem#kinetic-resistance)
- [Armor Protection](https://github.com/bruno-medeiros1/elytra-essentials/wiki/UpgradeSystem#armor-protection)
- [Armor Toughness](https://github.com/bruno-medeiros1/elytra-essentials/wiki/UpgradeSystem#armor-toughness)

***


## Max Velocity

Description: Increases the maximum speed limit you can reach while gliding. This bonus is added on top of the default and per-world speed limits set in the config.
- Max Level: 5
- Bonus: `+10 km/h` per level


***


## Flight Efficiency

Description: Grants a percentage chance to not consume flight time each second, making your flights last longer and saving a valuable resource.
- Max Level: 5
- Bonus: `+5%` chance per level

> [!WARNING]
> This upgrade will only appear in the GUI if the Flight Time Limit system is enabled in `config.yml`.


***


## Boost Power

Description: Increases the forward thrust and acceleration gained from using your configured boost item.
- Max Level: 5
- Bonus: `+10%` boost force per level


***


## Armor Durability

Description: Increases the maximum durability of the elytra's armor plating, allowing it to absorb more damage before shattering.
- Max Level: 3
- Bonus: `+50 max durability` per level


***


## Kinetic Resistance

Description: Grants a percentage chance to completely negate all damage and knockback from flying into a wall.
- Max Level: 3
- Bonus: `+15%` chance per level

> [!WARNING]
> This upgrade will only appear in the GUI if the global kinetic-energy-protection feature is disabled in `config.yml`, allowing for a more progression-based approach to this protection.


***


## Armor Protection

Description: Adds a permanent bonus to the base armor points provided by your Armored Elytra, increasing your overall damage reduction.
- Max Level: 2
- Bonus: `+0.5` armor points per level


***


## Armor Toughness

Description: Adds a permanent bonus to the armor toughness of your Armored Elytra, which is especially effective at reducing high-damage attacks.
- Max Level: 2
- Bonus: `+0.5` toughness points per level