# Description

Projectile entity effects are effects that are applied to a specific entity from a projectile (usually, but not always from being hit by the projectile).

# Parents

This object is used by the following objects:

1. [ProjectileTargeting](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Projectile-Targeting)
1. [Projectile](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Projectile)

# Effect Types
## Damage
Deals an amount of damage to the entity. To see available damage types, see [this](https://minecraft.wiki/w/Damage_type#List_of_damage_types) for vanilla damage types and [this](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Special-DamageTypes) for dragon survival damage types.

The key for this type is `"damage"`
### Schema
```
{
    "type": [DamageType]                // [Mandatory] || The type of damage dealt.
    "amount": [LevelBasedValue]         // [Mandatory] || The amount of damage dealt.
}
```
## Potion
Applies a list of [mob effects](https://minecraft.wiki/w/Effect) as determined by [PotionData](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/PotionData) to the entity.

The key for this type is `"potion"`
### Schema
```
{
    "potion": [PotionData] // [Mandatory] || The potion data to apply.
}
```
## Lightning
Spawns a lightning bolt on the target using [LightningData](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/LightningData).

The key for this type is `"lightning"`
### Schema
```
{ 
     "data": [LightingData] // [Mandatory] || The data for this effect.
}
```
## Particle
Creates particles on the given entity given [SpawnParticles](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/SpawnParticles) data.

The key for this type is `"particle"`.
### Schema
```
{
    "particle_data": [ParticleData]        // [Mandatory] || The data for the particles being spawned
    "particle_count": [LevelBasedValue]    // [Mandatory] || The number of particles to spawn
}
```
## Function
Runs a [function](https://minecraft.wiki/w/Function_(Java_Edition)) on the target.

The key for this type is '"function"'.
### Schema
```
{
    "function": [ResourceLocation]       // [Mandatory] || The location of the function file
}
```

