# Description
A dragon species defines all aspects of a dragon. It is the most important object when authoring content for Dragon Survival.

# Location
Dragon species are part of the data pack directory structure, highlighted below:
<div>
  <pre>
<img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/archive.png" width="20"> datapack name.zip
├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file.png" width="20"> pack.mcmeta
├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> data
    ├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> <i>namespace</i>
       ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file_directory.png" width="20"> dragonsurvival
          ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file_directory.png" width="20"> <b>dragon_species</b>
              ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file.png" width="20"> &lt;name&gt;.json
  </pre>
</div>

# Dependencies
This object references the following objects
1. [Dragon Stage](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonStage)
2. [Dragon Body](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonBody)
3. [Dragon Ability](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Dragon-Ability)
4. [Dragon Penalty](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonPenalty)
5. [Modifier](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Modifier)
6. [Diet Entry](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DietEntry)
7. [Misc Dragon Textures](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/MiscDragonTextures)

# Schema
```
{
  "starting_size": number,                            // [Optional] || The starting size of the dragon species. If empty, then use the minimum size of the smallest stage.
  "custom_stage_progression": [Dragon Stage],         // [Optional] || The dragon stage progression for this species. If empty, then use all default stages.
  "bodies": [Dragon Body],                            // [Optional]  || A list of dragon body types that are allowed for this species. If empty, then use all default body types.
  "abilities": [Dragon Ability],                      // [Optional]  || A list of abilities for the dragon species.
  "penalties": [Dragon Penalty],                      // [Optional]  || A list of penalties for the dragon species.
  "modifiers": [Modifier],                            // [Optional]  || A list of modifiers for the dragon species.
  "diet": [Diet Entry],                               // [Optional]  || The dietary information for the dragon species.
  "misc_resources": [Misc Dragon Textures]            // [Optional]  || Miscellaneous textures related to the dragon species.
}
```




