# Description

A ModifierWithDuration is a list of [Modifiers](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Modifier) that effect a given entity. A ModifierWithDuration is displayed identically to a vanilla mob effect to the player if `"is_hidden"` is set to false.

# Dependencies

1. [DurationInstanceBase](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DurationInstanceBase)

# Schema
```
{
    "base": [DurationInstanceBase]       // [Mandatory] || Base data for the duration instance.
    "modifiers": [Modifier]              // [Mandatory] || List of modifiers to apply.
}
```