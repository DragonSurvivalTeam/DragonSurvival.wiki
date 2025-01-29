# Description
A `Level Based Resource` is a lookup table of [Resource Locations](https://docs.neoforged.net/docs/misc/resourcelocation/) that has an entry per level.

# Parents
This object is used by the following objects:

* [Dragon Ability](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonAbility)
* [Generic Arrow Data](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Projectile#genericarrowdata)
* [Generic Ball Data](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Projectile#genericballdata)

# Entry
Contains the `Resource Location` and the level range to apply it.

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