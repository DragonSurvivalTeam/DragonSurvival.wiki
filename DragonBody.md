# Description

A dragon body represents the data for a dragon body type. It determines the visual look of the dragon (including the option for custom emotes, animations, and even models), as well as a few gameplay properties.

# Parents

This object is used by the following objects:

1. [DragonSpecies](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonSpecies)

# Dependencies

The object references the following objects:

1. [Modifier](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Modifier)
2. [DragonEmoteSet](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonEmoteSet)

# Schema
```
{
    "modifiers": [Modifier]               // [Mandatory] || List of modifiers to apply for this body type.
    "height_multiplier": [number]         // [Optional]  || The amount to multiply the height by for this body type. Defaults to 1.0.
    "has_extended_crouch": [bool]         // [Optional]  || Whether this body type crouches lower than normal. Defaults to false.
    "can_hide_wings": [bool]              // [Optional]  || Whether this body type has hide-able wings. Defaults to true.
    "custom_model": [ResourceLocation]    // [Optional]  || The location of the custom model to use. Defaults to "geo/dragon_model.geo.json".
    "bones_to_hide_for_toggle": [string]  // [Optional]  || The names of the bones to hide when toggling wings. Defaults to ["WingLeft", "WingRight, "SmallWingLeft", "SmallWingRight"]
    "emotes": [DragonEmoteSet]            // [Mandatory] || The list of emotes for this dragon body type to use.
}
```