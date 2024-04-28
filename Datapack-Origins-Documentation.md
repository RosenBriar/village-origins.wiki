This page explains every power in detail, while also linking the associated file. This was made as a reference for people looking to get into origins datapacking, or for people interested in exact values for certain abilities. Remember to use `ctrl+f` if you need something specific.

# General Pack
[`village-origins/data/general`](https://github.com/JuniperLucia/village-origins/tree/main/global_packs/required_data/village-origins/data/general)

## Common
[`/origins/common.json`](https://github.com/JuniperLucia/village-origins/blob/main/global_packs/required_data/village-origins/data/general/origins/common.json)
> - Icon: `minecraft:rooted_dirt`
> - Total Number of Powers(\*): 0

## Global Powers
[`/global_powers/general.json`](https://github.com/JuniperLucia/village-origins/blob/main/global_packs/required_data/village-origins/data/general/global_powers/general.json)
> - Icon: N/A
> - Total Number of Powers(\*): 3
> - Applies _EXCLUSIVELY_ to player entities

### no_pet_dmg.json `(hidden)`
[`/powers/no_pet_dmg.json`](https://github.com/JuniperLucia/village-origins/blob/main/global_packs/required_data/village-origins/data/general/powers/no_pet_dmg.json)
> Multiplies damage dealt towards entities in which you are considered the 'owner' by zero.

### gl_nether_roof.json `(hidden)`
[`/powers/gl_nether_roof.json`](https://github.com/JuniperLucia/village-origins/blob/main/global_packs/required_data/village-origins/data/general/powers/gl_nether_roof.json)
> Teleports the player down five blocks if they get within a three block radius of the nether roof. The nether roof is considered to be `y=192`. Only triggers in the nether dimension.

(\*) Includes sub-powers under `origins:multiple`