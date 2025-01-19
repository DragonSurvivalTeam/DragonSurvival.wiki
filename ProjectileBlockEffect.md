# Description

Projectile block effects are effects that are applied to a specific block from a projectile (usually, but not always from being hit by the projectile).

# Parents

This object is used by the following objects:

1. [ProjectileTargeting](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Projectile-Targeting)
1. [Projectile](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/Projectile)

# Effect Types
## Particle
Creates particles on the given block given [SpawnParticles](https://github.com/DragonSurvivalTeam/DragonSurvival/wiki/SpawnParticles) data.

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