# Description
A penalty effect is a negative effect that occurs when the penalty triggers.

# Parents

This object is used by the following objects:

1. [DragonPenalty](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonPenalty)

# Penalty Effects
## Take Damage
Take damage when the penalty triggers. To see available damage types, see [this](https://minecraft.wiki/w/Damage_type#List_of_damage_types) for vanilla damage types and [this](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Special-DamageTypes) for dragon survival damage types.

The key for this type is `"take_damage"`
### Schema
```
{
     "type": [DamageType]    // [Mandatory] || The damage type that is dealt.
     "amount": [number]      // [Mandatory] || The amount of damage dealt.
}
```
## Mob Effect
Apply the specified mob effect each penalty trigger.

The key for this type is `"mob_effect"`
### Schema
```
{
    "effects": [MobEffect]   // [Mandatory] || The effects applied by the penalty.
    "amplifier": [number]    // [Mandatory] || The amplifier of the effects.
    "duration": [number]     // [Mandatory] || The duration of the effects.
}
```
## Item Blacklist
Prevent the specified items from being held in hand or equipped.

The key for this type is `"item_blacklist"`
### Schema
```
{
    "items": [Item]         // [Mandatory] || The items not allowed by the penalty.
}
```