# Particle, ParticleCircle
Particle is the base class for all particle systems. ParticleCircle and ParticlePoly inherit from it.

If a function returns multiple values you can get all of them as variables like this:

`local x, y = Particle:getPos()` or `local x1, y1, x2, y2 = Particle:getBounds`
## update()
Updates and draws that particle system.

## clearParticles()
Clears all particles from that particle system.

## getParticles()
|Property|Default value|
|----|-----|
|particles|{}|

Returns a table of all particles currently in that system.

## create(amount) / add(amount)
Creates the specified amount of particles with the current parameters.
## Position
|Property|Default value|
|----|-----|
|x|0|
|y|0|

### getPos()
Returns the particle system's X and Y position. 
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
### setSize(min, max) / setSize(size)
Sets the minimum and maximum possible size particles from that system can be or sets the exact size of all particles from that system.

## Spread
|Property|Default value|
|----|-----|
|min|0°|
|max|359°|
### getSpread()
Returns the minimum and maximum angle particles from that system can move towards.

### setSpread(min, max) / setSpread(angle)
Sets the minimum and maximum angle particles from that system can move towards or sets the only angle particles from that system can move towards.

## Speed
|Property|Default value|
|----|-----|
|min|1|
|max|1|
### getSpeed()
Returns the minimum and maximum possible speed of particles from that system.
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
### setThickness(min, max) / setThickness(thickness)
Sets the minimum and maximum thickness of the lines drawing the shapes from that particle system or sets the thickness of all lines drawing the shapes from that particle system.
## Colour
|Property|Default value|
|----|-----|
|colour|playdate.graphics.kColorBlack|
### getColor() / getColour()
Returns the current colour as an int.
### setColor([colour](https://sdk.play.date/1.12.3/#f-graphics.setColor)) / setColour([colour](https://sdk.play.date/1.12.3/#f-graphics.setColor))
Sets the colour of the particles from that system.
## Mode
|Property|Default value|
|----|-----|
|mode|[Particles.modes.DISAPPEAR](#modes)|
### getMode()
Returns the current mode as a value from 0 to 3.
### setMode([mode](#modes))
Sets the current mode of that particle system to the specified value.
## Lifespan
Only used by [Particles.modes.DISAPPEAR & Particles.modes.STAY](#modes)
|Property|Default value|
|----|-----|
|min|1|
|max|1|
### getLifespan()
Returns the minimum and maximum lifespan particles from that system may last for
### setLifespan(min, max) / setLifespan(lifespan)
Sets the minimum and maximum lifespan of particles from that system or the lifespan of all particles from that system.
## Decay
Only used by [Particles.modes.DECAY](#modes)
|Property|Default value|
|----|-----|
|decay|1|
### getDecay()
Returns how much particles decay by every frame.
### setDecay(decay)
Sets how much particles decay by every frame.
## Bounds
Only used by [Particles.modes.LOOP](#modes)
|Property|Default value|
|----|-----|
|x1|0|
|y1|0|
|x2|0|
|y2|0|
### getBounds()
Returns all 4 values. x1 and y1 for the top left corner, x2 and y2 for the bottom right.
### setBounds(x1, y1, x2, y2)
Sets the edges that particles from that system will loop around.

# ParticlePoly
ParticlePoly inherits from [Particle](#particle-particlecircle) so all [Particle](#particle-particlecircle) functions also work with ParticlePolys.
## Angular
### getAngular()
|Property|Default value|
|----|-----|
|min|0|
|max|0|

Returns the possible angular velocity of particles spawned by that particle system.
### setAngular(min, max) / setAngular(angular)
Set the minimum and maximum angular velocity for particles from that particle system or the angular velocity of all particles in the system.
## Points
### getPoints()
|Property|Default value|
|----|-----|
|min|3|
|max|3|

Returns the possible angular velocity of particles spawned by that particle system.
### setPoints(min, max) / setPoints(points)
Set the minimum and maximum amount of points for particles from that particle system or the amount of points for all particles in the system.
# Particles

### modes
All particle modes, set with [setMode](#Mode)(Particles.modes.MODENAME).
|Property|Description|Value|
|----|-----|-----|
|DISAPPEAR|Particles will move as long as their lifetime is > 0. ([Lifespan](#lifespan) decreases by .1 evey frame)|0|
|DECAY|Particles will move as long as their size is > 0. ([Size](#size) decreases by [decay](#decay) every frame)|1|
|LOOP|Particles will not disappear unless [clearParticles](#clearParticles) or [clearAll](#clearall) is called. If bounds are given, particles will loop between them.|2|
|STAY|Particles will not disappear unless [clearParticles](#clearParticles) is called, [clearAll](#clearall) is called, or, if bounds are given, when they leave them.|3|

### update()
Updates all particle systems.

### clearAll()
Clears all particle systems (does not delete them, only removes their particles).