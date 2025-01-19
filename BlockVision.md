# Description

A block vision is a persistent modifier that grants you the ability to see certain blocks through walls with an outline.

# Dependencies

1. [DurationInstanceBase](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DurationInstanceBase)

# Schema
```
{
    "base": [DurationInstanceBase]                 // [Mandatory]  || Base data for the duration instance.
    "blocks": [Block]                              // [Mandatory]  || The list of blocks to search for.
    "range": [LevelBasedValue]                     // [Mandatory]  || How far the block vision searches for valid blocks.
    "colors": [TextColor]                          // [Mandatory]  || The color(s) of the outline. More colors means that it will shift between the list of defined colors.
}
```