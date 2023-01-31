# Particle
The base class for all particle systems.

## ParticleCircle

# Particles

### modes
|Property|Description|
|----|-----|
|DISAPPEAR|Particles will move as long as their lifetime is > 0. (Lifetime decreases by .1 evey frame)|
|DECAY|Particles will move as long as their size is > 0. (Size decreases by decay every frame)|
|SLOW|Particles will move as long as their speed is > 0. (Speed decreases by decay every frame)|
|LOOP|Particles will not disappear unless clearParticles or [clearAll](https://github.com/PossiblyAxolotl/pdParticles/wiki/_new#clearall) is called. If bounds are given, particles will loop between them.|
|BOUNCE|Particles will not disappear unless clearParticles or [clearAll](https://github.com/PossiblyAxolotl/pdParticles/wiki/_new#clearall) is called. If bounds are given, particles will bounce between them.|

### update()
Updates all particle systems.

### clearAll()
Clears all particle systems (does not delete them, only removes their particles).