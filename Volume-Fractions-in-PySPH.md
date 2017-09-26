# Volume Fractions in PySPH

Volume Fractions is a method to simulate multiple materials in SPH. Instead of having particles made up of a single material, the particles are split into fractions of different materials. This works especially well to handle the dissolution of small amounts of solute in solvent, because if they had to be represented by pure particles, small ratios would require too many particles.

### Different methods

[Krištof, P., Beneš, B., Křivánek, J., & Št'ava, O. (2009)](http://hpcg.purdue.edu/bbenes/papers/Kristof09EG.pdf)
Hydraulic erosion using smoothed particle hydrodynamics

In this paper, erosion from rivers is simulated in 3D using SPH. Erosion in rivers occurs when the shear force of water picks up particulates such as mud or silt from the bottom. The solid material is suspended in the water, and slowly settles down to the bottom, depositing when the liquid velocity is low.