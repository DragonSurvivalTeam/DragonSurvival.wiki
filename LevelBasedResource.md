# Description

A LevelBasedResource is a lookup table of ResourceLocations that has an entry per level.

# Parents

This object is used by the following objects:

1. [DragonAbility](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonAbility)

# TextureEntry
An entry that contains the ResourceLocation and the level range to apply it.
## Schema
```
{
    "texture_resource": [ResourceLocation]  // [Mandatory] || The texture resource to use.
    "from_level": [number]                  // [Mandatory] || The level to start applying this resource from.
}
```
# Schema
```
{
    "texture_entries": [TextureEntry]        // [Mandatory] || The list of texture entries.
}
```