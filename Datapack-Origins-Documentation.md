This page explains every power in detail, while also linking the associated file. This was made as a reference for people looking to get into origins datapacking, or for people interested in exact values for certain abilities. Remember to use `ctrl+f` if you need something specific.

If you're using this page as a guide, remember to cross-reference it with [the Origin's documentation](https://origins.readthedocs.io/en/latest/).

# General Pack
[`village-origins/data/general`](https://github.com/JuniperLucia/village-origins/tree/main/global_packs/required_data/village-origins/data/general)

## Common
`/origins/common.json`
> - Icon: `minecraft:rooted_dirt`
> - Total Number of Powers(\*): 0

## Global Powers
`/global_powers/general.json`
> - Icon: N/A
> - Total Number of Powers(\*): 3
> - Applies _EXCLUSIVELY_ to player entities

### no_pet_dmg.json `(hidden)`
`/powers/no_pet_dmg.json`
> - Type: `origins:multiply_damage_dealt`
> - ID: `general:no_pet_dmg`
> - Multiplies damage dealt towards entities in which you are considered the 'owner' by zero.

### gl_nether_roof.json `(hidden)`
`/powers/gl_nether_roof.json`
> - Type: `origins:action_over_time`
> - ID: `general:gl_nether_roof`
> - Teleports the player down five blocks if they get within a three block radius of the nether roof. The nether roof is considered to be `y=192`. Only triggers in the nether dimension.

---
# Unique Pack
[`village-origins/data/unique`](https://github.com/JuniperLucia/village-origins/tree/main/global_packs/required_data/village-origins/data/unique)

## Lizardfolk
`/origins/lizardfolk.json`
> - Icon: `minecraft:green_dye`
> - Total Number of Powers(\*): 13

### Small Stature
`/powers/lf_small_stature.json`
> - Type: `origins:action_on_callback`
> - ID: `unique:lf_small_stature`
> - Resizes the player's model to be 80% of the starting size. Uses the `/scale` command from Pehkui.

---
(\*) Includes sub-powers under `origins:multiple`