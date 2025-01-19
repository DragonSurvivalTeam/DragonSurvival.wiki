# Description

An oxygen bonus is a persistent modifier to the amount of oxygen you get in a specific fluid.

# Schema
```
{
    "id": [ResourceLocation]                 // [Mandatory]  || The ID of the oxygen bonus.
    "fluid_type": [FluidType]                // [Optional]   || A list of fluid types to modify. If empty, boost oxygen for all fluid types.
    "oxygen_bonus": [LevelBasedValue]        // [Mandatory]  || The amount to modify the oxygen by.
    "duration": [LevelBasedValue]            // [Optional]   || The duration of the effect. If empty, it has an infinite duration.
    "custom_icon": [ResourceLocation]        // [Optional]   || A custom icon for the effect. If empty, uses the icon of the ability.
    "is_hidden": [boolean]                   // [Optional]   || Whether the effect is hidden or not. Defaults to false.
}
```