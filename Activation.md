# Description
The activation describes all the properties of how an ability activates, as well as its cost for use. This includes things like passive costs for abilities that aren't directly cast.

# Parents
This object is used by the following objects
1. [DragonAbility](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonAbility)

# Dependencies
This object references the following objects
1. [ActivationType](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Activation)
2. [LevelBasedValue](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/LevelBasedValue)
3. [ManaCost](https://minecraft.wiki/w/Activation)
4. [Sound](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Activation)
5. [Animations](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Activation)

# Schema
```
{
  "type": [Activation],                        // [Mandatory] || The activation type
  "initial_mana_cost": [LevelBasedValue],      // [Optional]  || The initial mana cost when the ability is successfully cast.
  "continuous_mana_cost": [ManaCost],          // [Optional]  || The mana cost per tick whilst channeling the ability.
  "cast_time": [LevelBasedValue],              // [Optional]  || Cast time for the ability.
  "cooldown": [LevelBasedValue]                // [Optional]  || Cooldown for the ability.
  "sound": [Sound]                             // [Optional]  || Sound effects for the ability.
  "animations": [Animations]                   // [Optional]  || Animations for the ability.
}
```
# ManaCost

The ManaCost is a structure used to determine the type of continuous mana cost an activation is using. 
There are two types: "ticking" and "reserved".

A ticking mana cost is a cost that is paid each tick while the ability is being channeled, if the ability's activation type is "active_channeled".

A reserved mana cost is the amount that your max mana is reduced by if the ability is active (but not necessarily being cast or channeled). This can be used on any activation type.

## Schema
```
{
  "type": [Activation],             // [Mandatory] || The mana cost type.
  "amount": [LevelBasedValue]       // [Mandatory] || The cost per tick if it is ticking, or the amount reserved if it is reserved.
}
```
# Sound

The sound for an activation includes the various sound effects that play during the different phases of an ability.

It is important to understand the distinction between when an ability is charging versus when an ability is actually being cast; the start sound plays when the ability is actually cast (e.g when a fireball is shot or fire breath starts coming out), but the charging sound plays while the ability is charging (before any of those example effects begin happening).

All of these entries use [SoundEvents](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/SoundEvent) 

## Schema
```
{
   "start": [SoundEvent],           // [Optional] || The sound effect that plays when charging is complete and the ability activates.
   "charging": [SoundEvent],        // [Optional] || The sound effect that plays whilst the ability is being charged (while the bar is being filled).
   "looping": [SoundEvent],         // [Optional] || The sound effect that plays whilst the ability is being channeled.
   "end": [SoundEvent]              // [Optional] || The sound effect that plays when casting is completed (for an instant ability, this happens the second charging is complete, or for a channeled ability when you stop channeling the effect).
}
```
