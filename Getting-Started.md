# Setup
1. Download the newest version of pdParticles from the code tab.

2. Add pdParticles.lua to the same directory as your main.lua file.

3. In your main.lua file add:

```lua
import "CoreLibs/graphics"

import "coreLibs/object"

import "pdParticles"
```

# Making a Particle
To create a new particle create a variable using the ParticleCircle class. Also give it an x and y position somewhere on the screen

```lua
local p = ParticleCircle(200, 120)
```

You can modify all of the values with the functions detailed in the [classes](https://github.com/PossiblyAxolotl/pdParticles/wiki/Classes) page.

to make all particles the same size use the setSize function with 1 argument: 
```lua 
p:setSize(1)
```

To make your particles vary in size, still use the setSize function but with 2 arguments to give it a range: 
```lua
p:setSize(15, 25)
```

The particle mode decides whether the particle will disappear or stay until removed. By using the [DECAY](https://github.com/PossiblyAxolotl/pdParticles/wiki/Classes#modes) particle mode, particles will shrink rapidly until they disappear. 
```lua
p:setMode(Particles.modes.DECAY)
```

Finally I will set the speed the particles move at. This one can also take in a range. 
```lua
p:setSpeed(3, 7)
```

Now we can spawn our particle by typing 
```lua 
p:add(20)
```
to create 20 particles with those parameters and call 
```lua
p:update()
``` 
every frame to update the particles. If you have multiple systems you can also call 
```lua 
Particles:update()
``` 
instead to update all of them.

This will create an effect that looks something like this:

![playdate-20230131-144652](https://user-images.githubusercontent.com/76883695/215879473-da36c571-96ee-4474-af32-86ec2bf41116.gif)

There is a lot more you can do with this library with things like ParticlePolys and ParticleImages so I hope you have fun messing with this

![playdate-20230201-000033](https://user-images.githubusercontent.com/76883695/215965169-3f23262a-8857-46ce-b694-05637c384712.gif)

(this video is taken from one of the example projects [here!](https://github.com/PossiblyAxolotl/pdParticles/tree/main/Examples/Particle%20Player))