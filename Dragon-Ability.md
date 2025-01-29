# Description
A dragon ability defines the characteristics of a single ability. This includes its activation (how do you use it), the way it is upgraded, and the various game actions that occur when it is active.

# Location
Dragon abilities are part of the data pack directory structure, highlighted below:
<div>
  <pre>
<img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/archive.png" width="20"> datapack name.zip
├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file.png" width="20"> pack.mcmeta
├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> data
    ├── <img src="https://minecraft.wiki/images/thumb/File_directory.png/16px-File_directory.png?8a409" width="20"> <i>namespace</i>
       ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file_directory.png" width="20"> dragonsurvival
          ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file_directory.png" width="20"> <b>dragon_abilities</b>
              ├── <img src="https://github.com/DragonSurvivalTeam/DragonSurvival/blob/1.21.1/.github/wiki_icons/file.png" width="20"> &lt;name&gt;.json
  </pre>
</div>

# Parents
This object is used by the following objects:
1. [DragonSpecies](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonSpecies)

# Dependencies
This object references the following objects
1. [Activation](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Activation)
2. [Upgrade Type](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/UpgradeType)
3. [Predicate](https://minecraft.wiki/w/Predicate) (mod specific predicates [here](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Special-Predicates))
4. [Action Container](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/ActionContainer)
5. [Level Based Resource](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Level-Based-Resource)

# Schema
```
{
  "activation": [Activation],                    // [Mandatory] || How the ability is activated.
  "upgrade": [UpgradeType],                      // [Optional]  || The way this ability is upgraded. If empty, it is always at level 1.
  "usage_blocked": [Predicate],                  // [Optional]  || The conditions under which the ability does not activate.
  "actions": [ActionContainer],                  // [Optional]  || The actions that this ability does.
  "can_be_manually_disabled": [boolean],         // [Optional]  || Determines whether the ability can be disabled in the species screen ('true' by default)
  "icon": [LevelBasedResource],                  // [Mandatory] || A list of icons for the ability per level.
}
```