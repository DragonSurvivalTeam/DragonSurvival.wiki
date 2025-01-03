# Description

An AbilityEntityEffect is an effect from an ability that is applied to a specific entity. Each effect applies to one entity at a time, determined by the [AbilityTargeting](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/AbilityTargeting).

# Parents

This object is used by the following objects:

1. [AbilityTargeting](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/AbilityTargeting)

# AbilityEntityEffect Types
## Damage
Deals an amount of damage to the entity. To see available damage types, see [this](https://minecraft.wiki/w/Damage_type#List_of_damage_types) for vanilla damage types and [this](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Special-DamageTypes) for dragon survival damage types.

The key for this type is `"damage"`
### Schema
```
{
    "type": [DamageType]                // [Mandatory] || The type of damage dealt.
    "amount": [LevelBasedValue]         // [Mandatory] || The amount of damage dealt.
}
```
## Modifier
Applies a list of [ModifierWithDuration(s)](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/ModifierWithDuration) to the entity.

The key for this type is `"modifier"`
### Schema
```
{
    "modifiers": [ModifierWithDuration] // [Mandatory] || The list of modifiers to apply.
}
```
## Potion
Applies a list of [mob effects](https://minecraft.wiki/w/Effect) as determined by [PotionData](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/PotionData) to the entity.

The key for this type is `"potion"`
### Schema
```
{
    "potion": [PotionData] // [Mandatory] || The potion data to apply.
}
```
