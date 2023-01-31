# Particle, ParticleCircle, ParticlePoly
Particle is the base class for all particle systems. ParticleCircle and ParticlePoly inherit from it.

# Particles

### modes
All particle modes, set with setMode(Particles.modes.MODENAME).
|Property|Description|
|----|-----|
|DISAPPEAR|Particles will move as long as their lifetime is > 0. (Lifetime decreases by .1 evey frame)|
|DECAY|Particles will move as long as their size is > 0. (Size decreases by decay every frame)|
|LOOP|Particles will not disappear unless clearParticles or [clearAll](#clearall) is called. If bounds are given, particles will loop between them.|
|BOUNCE|Particles will not disappear unless clearParticles or [clearAll](#clearall) is called. If bounds are given, particles will bounce between them.|

### update()
Updates all particle systems.

### clearAll()
Clears all particle systems (does not delete them, only removes their particles).