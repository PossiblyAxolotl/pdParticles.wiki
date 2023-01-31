# Particle, ParticleCircle, ParticlePoly
Particle is the base class for all particle systems. ParticleCircle and ParticlePoly inherit from it.

## Position
|Property|Default value|
|----|-----|
|x|0|
|y|0|

### getPos()
Returns the particle system's X and Y position. 

Ex: `local x, y = Particle:getPos()`
### moveTo(x, y)
Moves the particle system to the specified x and y.
### moveBy(x, y)
Moves the particle system by the specified x and y.

## Size
|Property|Default value|
|----|-----|
|min|10|
|max|10|
### getSize()
Returns the minimum and maximum size particles from that system can be. 

Ex: `local min, max = Particle:getSize()`
### setSize(min, max) / setSize(size)
Sets the minimum and maximum possible size particles from that system can be or sets the exact size of all particles from that system.

## Spread
|Property|Default value|
|----|-----|
|min|0°|
|max|359°|
### getSpread()
Returns the minimum and maximum angle particles from that system can move towards.

Ex: `local min, max = Particle:getSpread()`
### setSpread(min, max) / setSpread(angle)
Sets the minimum and maximum angle particles from that system can move towards or sets the only angle particles from that system can move towards.

## Speed
|Property|Default value|
|----|-----|
|min|1|
|max|1|
### getSpeed()
Returns the minimum and maximum possible speed of particles from that system.

Ex: `local min, max = Particle:getSpeed()`
### setSpeed(min, max) / setSpeed(speed)
Sets the minimum and maximum possible speed of particles from that system or sets the speed of all particles from that system.

## Thickness
|Property|Default value|
|----|-----|
|min|0|
|max|0|

A value of 0 means the particles will be filled in completely

### getThickness()
Returns the minimum and maximum thickness of the lines drawing the shapes from that particle system. 

Ex: `local min, max = Particle:getThickness`
### setThickness(min, max) / setThickness(thickness)
Sets the minimum and maximum thickness of the lines drawing the shapes from that particle system or sets the thickness of all lines drawing the shapes from that particle system.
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