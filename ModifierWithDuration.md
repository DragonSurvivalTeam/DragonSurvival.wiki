# Description

A ModifierWithDuration is a list of [Modifiers](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Modifier) that effect a given entity. A ModifierWithDuration is displayed identically to a vanilla mob effect to the player if `"is_hidden"` is set to false.

# Schema
```
{
    "id": [ResourceLocation]             // [Mandatory] || The ID of the modifier.
    "icon": [ResourceLocation]           // [Optional]  || The icon shown if the modifier is displayed as a mob effect. Has a default icon if empty.
    "modifiers": [Modifier]              // [Mandatory] || List of modifiers to apply.
    "duration": [LevelBasedValue]        // [Optional]  || How long the modifiers should last. Is infinite duration if empty (a value of -1).
    "is_hidden": [bool]                  // [Optional]  || Whether this should be displayed as a mob effect to the player. False by default.
}
```