# Description

A harvest bonus is a tool level bonus to breaking specific types of blocks. For example, cave dragons have a harvest bonus to break various stone blocks, so they are able to break stone even without a tool and still collect blocks from it. You can also adjust the break speed of those blocks in a harvest bonus.

# Schema
```
{
   "id": [ResourceLocation]                      // [Mandatory] || The ID for the harvest bonus.
   "blocks": [Block]                             // [Mandatory] || The list of blocks for the harvest bonus.
   "harvest_bonus": [LevelBasedValue]            // [Optional]  || The harvest bonus to breaking the listed blocks.
   "break_speed_multiplier": [LevelBasedValue]   // [Optional]  || The break speed multiplier for breaking the listed blocks.
   "duration": [LevelBasedValue]                 // [Optional]  || The duration the harvest bonus lasts. Defaults to infinite duration (-1).
   "custom_icon": [ResourceLocation]             // [Optional]  || The custom icon to use. Defaults to using the ability's icon.
   "is_hidden": [boolean]                        // [Optional]  || Whether the bonus is hidden. Defaults to false.
}
```