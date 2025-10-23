
<a id="TMP_542a"></a>

# SimPla \- Simulated Plasma

SimPla, or Simulated Plasma, is a TokaLab module used to simulate a plasma in a tokamak geometry by imposing a target separatrix (fixed boundary). SimPla has been developed for educational purposes and therefore it is based on the simplest (and less efficient) numerical approaches. 


The module implements a Grad\-Shafranov solver aiming at minimising the error on the Grad\-Shafranov equation and by imposing constant poloidal flux $\psi \;$ (*psi*) on the target separatrix.


The module contains three main classes: **tokamak**, **geometry** and **equilibrium**. 


The class **tokamak** aims at uploading the machine (standard is TokaLab), the scenario (standard is Single Null, SN), and the methodology for the kinetic profile simulation (at the moment, only analytic radial basis functions are implemented).  


The class **geometry** takes as input the class tokamak and generates the grid (standard is 70 x 80), the wall contours, and other utilities used later. 


The class **equilibrium** takes as input the class tokamak and geometry, generates the target separatrix given the scenario and solves the Grad\-Shafranov equation by imposing constant flux on the target separatrix. Then, critical points (O and X points) are found together with the Last Closed Flux Surface (LCFS) and the normalised poloidal flux $\psi_n$ (*psi\_n*) is evaluated. Therefore, the kinetic and F profiles are calculated. 

<a id="TMP_0303"></a>

# Class *tokamak*

The class tokamak is used to define the machine to be used and the (standard) scenario to upload. New machines and geometries are expected to be implemented inside this script, by allowing the rest of the pipeline (geometry and equilibrium) machine independent. 


The class tokamak contains six properties and three main methods. 


 **Properties:** 

| **Name**  | **Description**   |
| :-- | :-- |
| `machine`  | Name of the machine to use (string)   |
| `R0`  | Major radius of the tokamak (m)   |
| `a`  | Minor radius (m)   |
| `wall`  | Wall contour coordinates defining the tokamak wall   |
| `grid`  | Structure or array containing the full (R,Z) computational grid   |
| `config`  | Structure containing configuration hyperparameters   |


 **Functions:** 

-  *machine\_upload(machine)* 
-  *scenario\_upload(separatrix,Jt\_method)* 
-  *kinetic\_upload()* 

To generate tokamak documentation, please type the following command into the workspace: 

```matlab
doc tokamak
```

while using help you can see information for both the class: 

```matlab
 help tokamak
```

its properties:

```matlab
help tokamak.machine
help tokamak.R0
help tokamak.a
help tokamak.wall
help tokamak.grid
help tokamak.config
```

and methods (functions):

```matlab
help tokamak.machine_upload
help tokamak.scenario_upload
help tokamak.kinetic_upload
```

To use the tokamak class in your script, you need to initialise the class. Here, our class tokamak will be initialised with the name tok.

```matlab
tok = tokamak
```

By pressing disp(tok) in your command window you will see that tok now contains the properties, but they are empty. Therefore, you need to upload you machine. If you are using TokaLab standard geometry, you have two options: 


Option 1. 

```matlab
tok = tok.machine_upload("Tokalab")
```

Option 2. 

```matlab
tok = tok.machine_upload()
```

Once machine\_upload is used, some of the properties are uploaded in the class tokamak (tok). You can digit disp(tok) to see the new information. 

```matlab
disp(tok)
```

Then, you have to upload the scenario, which takes as input the variable separatrix and Jt\_method. Both are expected to be integers numbers (1, 2, etc.) and each number defines a separatrix and how the toroidal current is mapped as a function of the poloidal flux.   

```matlab
tok = tok.scenario_upload(1,1)
```

Then, the *kinetic\_upload* function should be used to update kinetic profile relative information. Analogously to *scenario\_upload*, *kinetic\_upload* is though to take a numeric input (*kinetic*) which defines one standard configuration. 


However, at the moment, only one configuration is implemented and therefore you have just to run the empty one. 

```matlab
tok = tok.kinetic_upload()
```
<a id="TMP_3c12"></a>

# Class *geometry*

This class allows to prepare the computational geometry for SimPla (and other module dependent on SimPla, like SynDiag). This class is machine independent since takes the input from the class **tokamak**.


The class **geometry** contains six properties and three main methods. 


 **Properties:** 

| **Name**  | **Description**   |
| :-- | :-- |
| `R0`  | Major radius of the tokamak (m)   |
| `a`  | Minor radius (m)   |
| `R`  | Vector or matrix containing the radial grid coordinates   |
| `Z`  | Vector or matrix containing the vertical grid coordinates   |
| `dR`  | Radial grid spacing   |
| `dZ`  | Vertical grid spacing   |
| `grid`  | Structure or array containing the full (R,Z) computational grid   |
| `wall`  | Wall contour coordinates defining the wall contours   |


 **Functions:** 

-  *import\_geometry(tokamak)* 
-  *build\_geometry( )* 
-  *inside\_wall( )* 
-  *geo\_operator( )* 

Similarly to the class tokamak, you need to initialise the geometry class:

```matlab
geo = geometry
```

Then, import\_geometry function imports fundamental geometric parameters (`R0`, `a`, `grid`, `wall`) from the `tokamak` class. 

```matlab
geo = geo.import_geometry(tok)
```

Therefore, with build\_geometry you construct the 2D computational grid used for equilibrium and other modules (e.g. SynDiag). It uses parameters such as `R0`, `a`, and grid hyperparameters (`N_R`, `N_Z`, `wall_thick`, `kappa_max`) to generate `R`, `Z`, and the mesh structures `Rg`, `Zg`.

```matlab
geo = geo.build_geometry()
```

By using inside\_wall, you create a logical mask identifying points inside the tokamak wall. The mask is stored in *`wall.inside`* and is used in computational routines and visualization tasks.

```matlab
geo = geo.inside_wall()
```

The function  *geo\_operator* can be used to generates a boundary operator matrix and associated indices. This matrix identifies grid points on the boundary of the computational domain and is used by solvers (e.g. Grad–Shafranov equation). See class  **equilbrium** and some **SimPla** related examples for deeper details. 

<a id="TMP_6390"></a>

# Class *equilibrium*

The **`equilibrium`** class is the core computational engine of the **SimPla** module within *TokaLab*, dedicated to solving the **magnetohydrostatic equilibrium (Grad–Shafranov equation)** in tokamak\-like configurations.


Its main goal is to provide a **modular and open framework** to:

-  compute the magnetic equilibrium from a **target separatrix** and configurable input parameters, 
-  generate self\-consistent magnetic and physical fields under MHD assumptions, 

 **Properties (structures):** 

| **Name**  | **Description**   |
| :-- | :-- |
| geo  | Structure containing geometry information (grid, wall, etc.)   |
| config  | Structure containing solver and plasma parameters   |
| separatrix  | Target separatrix object   |
| utils  | Utilities class (differential operators)   |
| toroidal\_curr  | Methods to evaluate toroidal current   |
| const  | Physical constants   |
| MHD\_prof  | MHD profile evaluator (pressure, F², magnetic fields)   |
| kin\_prof  | Kinetic profile evaluator (density, temperature, pressure)   |
| Opoint  | O\-point (magnetic axis)   |
| Xpoint  | X\-point (magnetic null)   |
| LCFS  | Last Closed Flux Surface   |
| psi\_ref  | Reference psi values for q\-profile   |
| q\_psi  | Magnetic safety factor profile   |


 **Properties (Main quantities):** 

| **Name**  | **Description**   |
| :-- | :-- |
| psi  | Poloidal flux \[Wb/(2π)\]   |
| Psi  | Poloidal flux \[Wb\]   |
| psi\_n  | Normalized poloidal flux   |
| Jt  | Toroidal current density   |
| Jr  | Radial current density   |
| Jz  | Vertical current density   |
| Bt  | Toroidal magnetic field   |
| Br  | Radial magnetic field   |
| Bz  | Vertical magnetic field   |
| p  | Plasma pressure   |
| F2  | F² field (used in Grad\-Shafranov solver)   |
| ne  | Electron density   |
| ni  | Ion density   |
| Te  | Electron temperature   |
| Ti  | Ion temperature   |
| pe  | Electron pressure   |
| pi  | Ion pressure   |


**Functions:**

-  `import_configuration(geo, config)` 
-  `import_classes()` 
-  `solve_equilibrium(psi)` 
-  `equi_pp()` 
-  `equi_pp2()` 
-  `compute_profiles()` 
-  `CriticalPoints(Ip, R, Z, inside_wall, Psi)` 
-  `find_LCFS()` 
-  `q_profile()` 
-  `plot_separatrix()` 
-  `plot_fields(field, equi_lines)` 

Similarly to the class `geometry`, you first need to initialise the equilibrium class:

```matlab
equi = equilibrium
```

The function `import_configuration` imports the geometry (`geo`) and solver configuration (`config`) parameters. It sets default parameters for the Grad\-Shafranov solver, such as maximum iterations, tolerances, update rate, and plotting options.

```matlab
equi = equi.import_configuration(geo, tok.config);
```

Next, `import_classes` loads all supporting classes needed for the equilibrium calculation: `separatrix` (target separatrix), `utils` (differential operators), `toroidal_curr` (toroidal current methods), `constants`, `MHD_prof` (pressure and F² evaluation), and `kin_prof` (kinetic profiles).

```matlab
equi = equi.import_classes();
```

The target separatrix is then defined using the `build_separatrix` method of the `separatrix` class. This prepares the desired flux surface geometry for the equilibrium solver.

```matlab
equi.separatrix = equi.separatrix.build_separatrix(equi.config.separatrix, equi.geo);
```

The equilibrium is computed by solving the Grad\-Shafranov equation with `solve_equilibrium`. This method iteratively computes the poloidal flux (`psi`), identifies critical points (O\-point and X\-point), and updates the toroidal current until convergence is achieved.

```matlab
equi = equi.solve_equilibrium();
```

Post\-processing with `equi_pp2` evaluates the normalized poloidal flux (`psi_n`), locates the O\-point and X\-point, and determines the Last Closed Flux Surface (LCFS). This prepares the equilibrium for profile evaluation and visualization.

```matlab
equi = equi.equi_pp2();
```

Finally, `compute_profiles` calculates MHD quantities (pressure, F², magnetic fields, currents) and kinetic profiles (densities, temperatures, pressures), storing them in the class properties for further analysis and plotting.

```matlab
equi = equi.compute_profiles();
```

Finally, you can plot your field by using a plotting function: 

```matlab
figure(2)
clf
equi.plot_fields("ne",1)
hold on
equi.geo.plot_wall
```
