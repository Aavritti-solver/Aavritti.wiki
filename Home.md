# Aavritti

**Aavritti** is a FEniCS-based Helmholtz solver developed at IIT Bombay. This package was created by **Vighnesh JR**, Bachelors student in Aerospace Engineering, graduating on 2025, inspired by his **DAAD WISE** internship with the Thermo-Fluid Dynamics group at TU Munich. Aavritti is derived from the `Helmholtz` package (made by the author during his internship) of the dynX module developed by the group. It is designed to solve:

- Acoustic modes using the Helmholtz equation.
- Acoustic response towards flame (Linearised, planned for future implementation).

_Aavritti_ stands for frequency in various Indian Languages, highlighting one of the main objectives behind building this solver. Furthermore as of now, Aavritti is only supported in Linux based Ubuntu operating systems ( as far as the author has tried)

## Sample Result

![Mode_shape](https://github.com/user-attachments/assets/0f57ee86-05de-4426-b60a-70c349154753)

## General Use Guidelines

1. Download the entire directory to your system.
2. Set up two conda environments:
   - One that supports FEniCS dolfin and UFL packages.
   - Another that supports the complex128 datatype for PETSc and SLEPc in Python.
3. All relevant files are located in the `Executables` directory.
4. Create a *TestCase* folder with the following subfolders:
   - `mesh`
   - `baseflow`
   - `result`
5. In the *TestCase* folder, create an executable file following the provided example format. To set the boundary conditions go to `Executables/Boundary_Conditions` and create or edit any _boundary.py_ file.
6. Run the executable Python file in the FEniCS environment with post-processing disabled. This builds the weak form matrices and saves them.
7. Rerun the same file in the complex PETSc environment to solve the FEM problem and save the solution.
8. Finally, run the executable file again in the FEniCS-supported environment with post-processing enabled. This converts the solution into a viewable `.xdmf` format for visualization in ParaView.

## Additional Software

1. **ParaView**: A Linux-based freeware for visualization, compatible with FEniCS. [ParaView](https://www.paraview.org/)
2. **Gmsh**: A tool for naming domains, boundaries, and meshing. [Gmsh](https://gmsh.info/)
3. **FreeCAD**: CAD software for creating geometries. [FreeCAD](https://www.freecad.org/)
## Extra Notes

### Mesh Generation

FEniCS can read `.xml` files. Follow these steps to process the geometry:

1. Create a geometry using FreeCAD (or Gmsh) and save it in `.brep` (boundary representation) format.
2. Import the `geometry.brep` file into Gmsh, name the important physical domains and boundaries, and save it as a `geometry.gmsh` file.
3. Using Gmsh's coding interface (C++ based), specify the meshing parameters and specifications. Mesh the geometry and export the mesh as a `geometry.msh` file.
   - **Note**: The version of FEniCS used supports only msh 2-ASCII format, not the default latest msh 4-ASCII format.
   - **Note**: Note down the numbering of physical regions in the `.msh` file.
4. Convert your `.msh` file to `.xml` file using the `dolfin-convert` command in your FEniCS environment. This can be done using your Linux Ubuntu terminal. An example is shown below:

```bash
   conda activate fenicsproject
   dolfin-convert geometry.msh geometry.xml
```
 
5. The above step should generate the following three .xml files. Make sure they are generated, otherwise there might be errors in the above steps:

    -  geometry.xml : the base file
    -  geometry_physical_region.xml : contains your naming of physical regions like domain and boundary or surface or line etc.
    -  geometry_facet_region.xml : contains topological boundary details.

### Conda Environment Setup

_Why are we running the code in 3 runs and that two in two different environments?_ This is because the inbuilt linear solver in FEniCS PETSc is of data type `numpy.float64` and for our applications we need complex valued boundary conditions especially when we have boundary conditions endowed with complex valued impedance. Thus we have to so do the solving process in an environment where you have installed petsc4py and slepc4py with scalar type `numpy.complex128`. Thus both building the matrices for FEM and the later post processing takes place in the environment with FEniCS build. This environment can be created using the following shell commands.
```shell
   conda create -n fenicsproject -c conda-forge fenics
   source activate fenicsproject
```
Similarly to build complex petsc environment, do the following shell commands.
```shell
   conda create -n petsc
   conda search petsc4py
   conda install -c conda-forge petsc4py=3.21.1=complex_hfb588b9_0
   conda install slepc4py
```
To run the executeable file in non postprocessing mode, follow the given below shell commands in the ubuntu terminal. The current directory should be where your exectuable file lies.
```shell
   conda activate feniscproject
   python3 TestCase.py False
```
For solving, open another terminal window, activate the petsc environment and run the code.
```shell
   conda activate petsc
   python3 TestCase.py False
```
This step should generate the solution files in `scipy.sparse` matrix format. In the postprocessing mode, these files are loaded into the mesh and stored as viewable Paraview files. For these run these
```shell
   conda activate fenicsproject
   python3 TestCase.py True
```
## Acknowledgements

This project development was directly inspired from a similar project under the guidance of Professor Wolfgang Polifke at TU Munich's Thermo-Fluid Dynamics group. The dynX package, from which Aavritti is derived from, was developed by Philipp Brokof (MSc.) and Gregoire Varillon (PhD), who supervised the author's internship at TUM.

- [Thermofluid Dynamics Group, TUM](https://www.epc.ed.tum.de/en/tfd/home/)