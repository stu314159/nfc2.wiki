Welcome to the nfc2 wiki!

This repository is a lattice Boltzmann-based computational fluid dynamics solver for rectangular channel internal flow simulations.  As the name indicates: it is intended as a numeric fluid channel and is intended for use in modeling expected fluid fields in a water channel or wind-tunnel (pick your fluid).  

The basic code is written for execution in a distributed parallel server environment.  Acceleration is available for this code from OpenACC directives.  The basic functionality has been tested for the Cray (cce 8.2.6 and newer) and PGI (15.10.0 and newer) compilers. 

Input files and data processing is accomplished with Python scripts. (requires: numpy and scipy)
Output binary data files are converted to legacy vtk file formats using Pythons scripts (requires: numpy)  A postprocessing script is also available that uses mpi4py to convert the files in parallel.

The following is a list of some of the most important code limitations:
1. D3Q15 lattice structure with LBGK bulk dynamics and crude turbulence model
2. Uniform regular lattice only; no local refinement available
3. Regularized inlet velocity ("west" boundary) and outlet pressure ("west boundary") available. 
3. Distributed parallel problem partitioning is geometric 1D only.  
4. Only single fluid models implemented at this time.

Of course, plans are in the works for improving functionality:
1. Selection of lattice structures to include D3Q19 and D3Q27
2. Regularized and multiple relaxation time bulk dynamics
3. 3D-Geometric and/or unstructured partitioning for better distributed parallel scalability
4. multiple-fluid models.

Any help you are interested in providing is welcome.
