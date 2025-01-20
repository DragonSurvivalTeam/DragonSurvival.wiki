# Description

A dragon body represents the data for a dragon body type. It determines the visual look of the dragon (including the option for custom emotes, animations, and even models), as well as a few gameplay properties.

# Location
Dragon bodies are part of the data pack directory structure, highlighted below:
<div>
  <pre>
<img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/archive.png" width="20"> datapack name.zip
├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file.png" width="20"> pack.mcmeta
├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> data
    ├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> <i>namespace</i>
       ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file_directory.png" width="20"> dragonsurvival
          ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file_directory.png" width="20"> <b>dragon_bodies</b>
              ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file.png" width="20"> &lt;name&gt;.json
  </pre>
</div>

# Parents

This object is used by the following objects:

1. [DragonSpecies](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonSpecies)

# Dependencies

The object references the following objects:

1. [Modifier](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Modifier)
2. [DragonEmoteSet](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonEmoteSet)

# MountingOffsets
An offset and scale to determine where to mount a player on this body type. The scale is multiplied by the bounding box extents of the dragon.

## Schema
```
{
    "offset": [Vec3]        // [Optional] || The offset to apply to the rider (defaults to zero).
    "scale": [Vec3]         // [Optional] || The scaled offset (by the mount's bounding box) to apply to the rider (defaults to zero).
}
```
# Schema
```
{
    "is_default": [boolean]               // [Optional]  || Whether this body type will be added to dragon species that have no defined body types. Defaults to false.
    "modifiers": [Modifier]               // [Mandatory] || List of modifiers to apply for this body type.
    "height_multiplier": [number]         // [Optional]  || The amount to multiply the height by for this body type. Defaults to 1.0.
    "has_extended_crouch": [bool]         // [Optional]  || Whether this body type crouches lower than normal. Defaults to false.
    "can_hide_wings": [bool]              // [Optional]  || Whether this body type has hide-able wings. Defaults to true.
    "model": [ResourceLocation]           // [Optional]  || The location of the custom model to use. Defaults to "geo/dragon_model.geo.json".
    "animation": [ResourceLocation]       // [Required]  || The location of the animation file to use.
    "bones_to_hide_for_toggle": [string]  // [Optional]  || The names of the bones to hide when toggling wings. Defaults to ["WingLeft", "WingRight, "SmallWingLeft", "SmallWingRight"]
    "emotes": [DragonEmoteSet]            // [Mandatory] || The list of emotes for this dragon body type to use.
    "mounting_offset": [MountingOffsets]  // [Mandatory] || The offsets for players trying to mount this body type.
}
```