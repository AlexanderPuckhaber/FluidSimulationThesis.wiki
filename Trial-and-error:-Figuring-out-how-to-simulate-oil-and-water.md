## Simulating Oil and Water

I wanted to simulate a mutiphase interaction between fluids of different densities, so I divided the fluid in hydrostatic_tank.py into two halves, and made the top half more dense than the bottom one. I multiplied the mass of the particles in the bottom half by 0.5, and assumed that the density would be changed later. This is the result:

![0a2415b_oil-0.5.gif](https://github.com/AlexanderPuckhaber/PySPH_Data/blob/master/hydrostatic_tank_mixing_tests/0a2415b_oil-0.5.gif)

It appears successful - the high-density "water" switches places with the low-density "oil" to become more stable. However, one can visibly see some "oil" stuck in patches at the bottom of the tank, almost as if it is being crowded by the other particles...

![32aa7a1_oil-0.05.gif](https://github.com/AlexanderPuckhaber/PySPH_Data/blob/master/hydrostatic_tank_mixing_tests/32aa7a1_oil-0.05.gif)

When the mass of the bottom particles was multiplied by a larger value, 0.05, the simulation was visibly unstable. It was clear that this approach could not scale and was not accurate because it changed the Volume and Pressure of the particles, and left the density unchanged!

Then I looked at the rayleigh_taylor.py example program to see how different densities were handled. It turns out that program used a hack to manually insert different rho0 and p0 values into the equations, and used two separate particle arrays for the fluids.

After debugging the hack by printing out which equations used rho0 and p0, I found the cluprit: StateEquation. So I modified it to use the individual rho0 value of each particle, just like the author suggested in this comment []. Then I merged both fluid arrays into one since the hack was no longer needed, and saw that the fluid behaved exactly the same as before.

In fact, it ran a bit faster: a speed increase of [] was observed.