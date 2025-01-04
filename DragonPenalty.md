# Description
A dragon penalty is a debuff for being a certain dragon species. This incldues things like vulnerability to water, fear of darkness, needing to drink water to survive, etc...

# Location
Dragon penalties are part of the data pack directory structure, highlighted below:
<div>
  <pre>
<img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/archive.png" width="20"> datapack name.zip
├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file.png" width="20"> pack.mcmeta
├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> data
    ├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> <i>namespace</i>
       ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file_directory.png" width="20"> dragonsurvival
          ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file_directory.png" width="20"> <b>dragon_penalties</b>
              ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file.png" width="20"> &lt;name&gt;.json
  </pre>
</div>

# Parents

This object is used by the following objects:

1. [DragonSpecies](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonSpecies)

# Dependencies

This object references the following objects:

1. [PenaltyEffect](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/PenaltyEffect)
2. [PenaltyTrigger](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/PenaltyTrigger)
3. [Predicate](https://minecraft.wiki/w/Predicate) (mod specific predicates [here](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Special-Predicates))

# Schema
```
{
    "icon": [ResourceLocation]       // [Mandatory] || The icon to use for this penalty.
    "condition": [Predicate]         // [Mandatory] || The conditions under which this penalty triggers.
    "effect": [PenaltyEffect]        // [Mandatory] || The effects from this penalty.
    "trigger": [PenaltyTrigger]      // [Mandatory] || The ways this penalty triggers.
}
```

