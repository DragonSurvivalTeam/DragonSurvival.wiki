# Description

A damage modification is a multiplier to the incoming damage of a set of types to a given entity. Each damage modification has a duration and an ID. To see available damage types, see [this](https://minecraft.wiki/w/Damage_type#List_of_damage_types) for vanilla damage types and [this](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Special-DamageTypes) for dragon survival damage types.

# Schema
```
{
    "id": [ResourceLocation]          // [Mandatory] || The ID for the modification.
    "types": [DamageType]             // [Mandatory] || The list of damage types to modify damage from.
    "multiplier": [LevelBasedValue]   // [Mandatory] || The amount to multiply the damage by.
    "duration": [LevelBasedValue]     // [Optional]  || The duration to apply the effect for. Defaults to infinite duration (-1).
    "custom_icon": [ResourceLocation] // [Optional]   || A custom icon for the effect. If empty, uses the icon of the ability.
    "is_hidden": [boolean]            // [Optional]   || Whether the effect is hidden or not. Defaults to false.
}
```