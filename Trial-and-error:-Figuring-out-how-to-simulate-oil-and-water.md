## Simulating Oil and Water

I wanted to simulate a mutiphase interaction between fluids of different densities, so I divided the fluid in hydrostatic_tank.py into two halves, and made the top half more dense than the bottom one. I multiplied the mass of the particles in the bottom half by 0.5, assuming that it would change the density. This is the result:

![0a2415b_oil-0.5.gif](https://github.com/AlexanderPuckhaber/PySPH_Data/blob/master/hydrostatic_tank_mixing_tests/0a2415b_oil-0.5.gif)

It appears successful - the high-density "water" begins to switch places with the low-density "oil" to become more stable. However, it seems a bit bouncy, so I wondered if the method could scale up. Here is an animation of oil and water where the oil particles are 0.05 times the mass of the water particles.

![32aa7a1_oil-0.05.gif](https://github.com/AlexanderPuckhaber/PySPH_Data/blob/master/hydrostatic_tank_mixing_tests/32aa7a1_oil-0.05.gif)

The simulation is visibly unstable. It was clear that this approach could not scale and was not accurate because it changed the Volume and Pressure of the particles, and left the density unchanged. I needed to find a way to change the density of the particles. Unfortunately, directly changing the density only worked for the first frame of the simulation: afterwards, the density of the fluid became uniform and equivalent to rho0, or the water density. When oil was set to 1.0*rho0 and the density of water was increased to 1.1*rho0, the water particles jumped up and out of the tank. Clearly, there was some Equation that was changing other variables to satisfy a constant rho0 value for other particles.

Then I looked at the rayleigh_taylor.py example program to see how different densities were handled. It turns out that program used a hack to manually insert different rho0 and p0 values into the equations, and used two separate particle arrays for the fluids.

After debugging the hack by printing out which equations used rho0 and p0, I found the culprit: StateEquation. So I modified it to use the individual rho0 value of each particle, just like the author suggested in this comment []. Then I merged both fluid arrays into one since the hack was no longer needed, and saw that the fluid behaved exactly the same as before.

In fact, it ran a bit faster: a speed increase of [] was observed.