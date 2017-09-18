# Simulating Diffusion in PySPH
The PySPH software makes it easy to add new variables to particles. To add a solute to a solution of SPH particles, all the researcher has to do is add a variable for the solute concentration for all the particles.

### Diffusion Equations
Chemicals such as table salt (NaCL) tend to dissolve in water. However, they take time to dissolve, spreading outward from high concentration to low. Krištof, P., Beneš, B., Křivánek, J., & Št'ava, O. (2009) cite a paper by Mohangan (2005) and state the equation in equation (15). Essentially, the diffusion gradient is multiplied by the kernel of particle interaction, the diffusion speed, for all neighbor particles.

[Diffusion code found here](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/sph/misc/diffusion.py)

Here is what the (first draft)[https://github.com/AlexanderPuckhaber/FluidSimulationThesis/commit/f1425724e326cba8a42a50e30e719a1902bbba39#diff-da58693576ff6894ee7865a3812e6057] looked like:

material_amount:
![material_amount_gif](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/examples/hydrostatic_tank_tests/366949/animated_diffusion_material_amount.gif?raw=true)
material_velocity:
![material_amount_gif](https://github.com/AlexanderPuckhaber/FluidSimulationThesis/blob/master/pysph/examples/hydrostatic_tank_tests/366949/animated_diffusion_material_velocity.gif?raw=true)
