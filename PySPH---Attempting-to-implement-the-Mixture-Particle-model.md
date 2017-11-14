## The Mixture Particle Model

The volume fraction technique outlined in [insert source] uses a *Mixture Particle*, a SPH particle that includes multiple phases/materials within itself using the Volume Fraction method.

It has all the standard SPH properties such as position, velocity, acceleration, mass, density, volume, etc. However, the different phases/materials can have different properties. For example, PySPH keeps track of spring force data for solids in a dozen variables. The Mixture Particle must contain all data for the phases/materials, data on the volume fractions of the phases/materials, as well as mixing velocities of the phases/materials for modeling diffusion. Finally, it must also condense the diverse properties into a total volume, mass, density, etc. for the ordinary SPH interactions.

### Using the MixtureParticle class to make custom Mixture Particles

The [MixtureParticle](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/sph/misc/mixture_particle.py) class is designed to hold all the data for the *template* of a Mixture Particle. It is constructed with base properties, and different phases/materials are added to it. 

It generates a dict of properties that looks like this example [water and oil]:

{'x':0, 'y':0, 'z': 0, 'h':5, other base values, 'water__frac':0.8, 'water_m': 0.1, 'oil__frac':0.2, 'oil_m':0.09}

These properties and default values can be used in the create_particles method to make a bunch of Mixture Particles. 

### Equations of State for Mixture Particles

[put more here, link stuff]

The Volume Fraction method requires that all particles maintain near-constant volume. Depending on the properties of the component phases/materials, properties such as overall mass, density, etc. can change; however for the Volume Fractions to have meaning, the Mixture Particle must have a constant volume [find source].

Unfortunately, PySPH doesn't seem to have good support for weakly compressible liquids with different densities (It probably has good support for gases because it has programs to handle shockwaves and such, but I haven't investigated). The [rayleigh_taylor.py](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/examples/rayleigh_taylor.py) program simulates the interaction between fluids with different densities, where the less dense fluid is below the fluid with greater density. This setup is unstable, and leads to a Rayleigh-Taylor instability. The example program creates a process_term that differentiates the target densities (rho0) and pressures (p0) of the liquids and injects it into the equations.

Requiring the user to create a process_term to handle different density phases/materials is OK to do occasionally, but it is a required feature of all Multiphase (Mixture Particle) simulations. The author of PySPH has noted ["this is an ugly hack"](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/examples/rayleigh_taylor.py#L115) about injecting parameters for different rho0 values and suggests that in the future, the equations would use the unique rho0 value for each particle. This seems like a simple fix, but I have attempted to change an equation involving rho0, [TaitEOSHGCorrection](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/sph/wc/basic.py#L67), and created [TaitEOSHGCorrectionVariableRho](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/sph/misc/mixture_particle_equations.py) to handle unique rho0 values. However, there are also additional equations that are created by the Scheme and run in the background, which also affect pressure, density, and therefore other variables such as volume through other equations. So I modified the State equation and put it in a new scheme [link file]


### Mixing Mixture Particles

[put stuff here, link stuff]