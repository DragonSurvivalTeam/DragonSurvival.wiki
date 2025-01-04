# Description
A dragon species defines all aspects of a dragon. It is the most important object when authoring content for Dragon Survival.

# Location
Dragon species are part of the data pack directory structure, highlighted below:
<div>
  <pre>
<img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/archive.png" width="20"> datapack name.zip
├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file.png" width="20"> pack.mcmeta
├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> data
    ├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> <i>namespace</i>
       ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file_directory.png" width="20"> dragonsurvival
          ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file_directory.png" width="20"> <b>dragon_species</b>
              ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/data_driven/.github/wiki_icons/file.png" width="20"> &lt;name&gt;.json
  </pre>
</div>

# Dependencies
This object references the following objects
1. [DragonStage](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonStage)
2. [DragonBody](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonBody)
3. [DragonAbility](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonAbility)
4. [DragonPenalty](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonPenalty)
5. [Modifier](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Modifier)
6. [DietEntry](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DietEntry)
7. [MiscDragonTextures](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/MiscDragonTextures)

# Schema
```
{
  "starting_size": number,                           // [Optional] || The starting size of the dragon species. If empty, then use the minimum size of the smallest stage.
  "custom_stage_progression": [DragonStage],         // [Optional] || The dragon stage progression for this species. If empty, then use all default stages.
  "bodies": [DragonBody],                            // [Optional]  || A list of dragon body types that are allowed for this species. If empty, then use all default body types.
  "abilities": [DragonAbility],                      // [Optional]  || A list of abilities for the dragon species.
  "penalties": [DragonPenalty],                      // [Optional]  || A list of penalties for the dragon species.
  "modifiers": [Modifier],                           // [Optional]  || A list of modifiers for the dragon species.
  "diet": [DietEntry],                               // [Optional]  || The dietary information for the dragon species.
  "misc_resources": [MiscDragonTextures]             // [Optional]  || Miscellaneous textures related to the dragon species.
}
```




