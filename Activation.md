# Description
The activation describes all the properties of how an ability activates, as well as its cost for use. This includes things like passive costs for abilities that aren't directly cast.

# Parents
This object is used by the following objects
1. [DragonAbility](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/DragonAbility)

# Dependencies
This object references the following objects
1. [ActivationType](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Activation)
2. [LevelBasedValue](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/LevelBasedValue)
3. [ManaCost](https://minecraft.wiki/w/Activation)
4. [Sound](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Activation)
5. [Animations](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Activation)

# Schema
```
{
  "activation": [Activation],                    // [Mandatory] || How the ability is activated.
  "upgrade": [UpgradeType],                      // [Optional]  || The way this ability is upgraded. If empty, it is always at level 1.
  "usage_blocked": [Predicate],                  // [Optional]  || The conditions under which the ability does not activate.
  "actions": [ActionContainer],                  // [Optional]  || The actions that this ability does.
  "icon": [LevelBasedResource],                  // [Mandatory] || A list of icons for the ability per level.
}
```