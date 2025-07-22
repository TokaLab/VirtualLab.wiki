In this page, we describe how to run VirtualLab by using some examples. 

# Example 1

## Modules

* SimPla - Simulated Plasma
* SynDign - Synthetic Diagnostics

## General Description 

This script outlines a comprehensive workflow for setting up and simulating a **tokamak equilibrium scenario** within the TokaLab framework. The process begins with the initialisation of a **_tokamak_ class**, followed by loading **standard TokaLab geometry**, **scenario**, and **kinetic profiles**.

Once this core data is loaded, the script imports the **_geometry_ class**, including the grid and wall. The **_Equilibrium_ class** is then used to prepare all necessary components for solving the _Grad–Shafranov equation_, thereby enabling the equilibrium simulation.

Finally, synthetic diagnostics are applied to the resulting equilibrium. This provides a method for generating and visualising expected diagnostic outputs based on the current configuration.

## MATLAB Script

Before running any MATLAB script or example, please make sure to execute the following function first:

> VirtualLab_init()

This command adds all the necessary VirtualLab paths required to run the various modules.

Then, to run example01, please open the script _example01.m_ in the folder _\examples_ 

At the beginning of each script, it is typical to clear the workspace and the command window using the `clear` and `clc` functions:

> clear; clc;

Next, initialize the tokamak class:

> % Initialize the tokamak class  
> tok = tokamak;

If you want to use the standard TokaLab geometry, scenario, and kinetic profiles (single null case), you can run the following upload functions without any input arguments:

> % Upload the geometry information of your tokamak  
> tok = tok.machine_upload();  
> tok = tok.scenario_upload();  
> tok = tok.kinetic_upload();  

Once the fundamental configuration data has been uploaded into the tokamak class instance (here named `tok`), you can initialize the geometry class and run its functions to import and prepare the geometry:

> % Initialize the geometry class  
> geo = geometry;  
> geo = geo.import_geometry(tok); % Import geometry from tokamak data  
> geo = geo.build_geometry(); % Prepare the computational grid  
> geo = geo.inside_wall(); % Evaluate wall.inside variable for fast equilibrium calculations  

With the geometry prepared, initialize the equilibrium class and import fundamental configuration data from the tokamak (`tok`) and geometry (`geo`) classes:

> % Initialize the equilibrium class
> equi = equilibrium;  
> equi = equi.import_configuration(geo, tok.config);  
> equi = equi.import_classes();  

Then, create the target separatrix curve:

> equi.separatrix = equi.separatrix.build_separatrix(equi.config.separatrix, equi.geo);

To visualize the wall and the target separatrix, you can use the built-in plotting functions:

> % Display uploaded geometry and target separatrix  
> figure(1)  
> clf  
> geo.plot_wall();  
> hold on  
> equi.plot_separatrix();  

The following image should appear on your MATLAB: 

<img height="400" alt="Fig1" src="https://github.com/user-attachments/assets/297f8d4a-9252-41a3-b03d-148ea5ab742e" />

Then, the equilibrium is evaluated solving Grad-Shafranov equation: 

> % solve equilibrium  
> equi = equi.solve_equilibrium();  

During the process, if not disabled, a plot showing the equilibrium iteration after iteration is shown: 

<img height="400" alt="Fig2" src="https://github.com/user-attachments/assets/6cdd2c9d-d6b8-43b9-a17c-e81494827d0d" />

Various post processing are made to evaluate the O-point, X-point and the Last Flux Closed Surface (LFCS): 

> % post processing (Opoint, Xpoint, LFCS)  
> equi = equi.equi_pp();  

and finally, the density, temperature and MHD profiles are evaluated:

> % mhd and kinetic profiles  
> equi = equi.compute_profiles();  

Then, a plotting function plot the electron temperature togheters with some flus surfaces and the geometry: 

<img height="400" alt="Fig3" src="https://github.com/user-attachments/assets/c15da46e-4a2b-4fb5-b25a-81c587f06640" />

Once you have generated your equilibrium, you can apply your diagnostics using SynDiag module. 

To use a diagnostics, at first you need to create the related class. For example, to use the **pick-up coils** you need to: 

1. Define the class: 
> PickUp = Diag_PickUpCoils();

2. Upload the geometry (here we use the standard geometry, defined by number 1). 
> PickUp = PickUp.Upload(1);

3. Simulate the diagnostic by providing the equilibrium class. 
> PickUp = PickUp.measure(equi);

The same procedure also works for other diagnostics like:  

**FluxLoops**  
> FluxLoops = Diag_FluxLoops();  
> FluxLoops = FluxLoops.Upload(1);  
> FluxLoops = FluxLoops.measure(equi);  

**SaddleCoils**  
> SaddleCoils = Diag_SaddleCoils();  
> SaddleCoils = SaddleCoils.Upload(1);  
> SaddleCoils = SaddleCoils.measure(equi);  

**Thomson Scattering**
> TS = Diag_ThomsonScattering();  
> TS = TS.Upload(1);  
> TS = TS.measure(equi);  

**Interferometer-Polarimeter**
> IntPol = Diag_InterferometerPolarimeter();  
> IntPol = IntPol.Upload(1);  
> IntPol = IntPol.measure(equi);  

## Python Script

Python example 01 is already implemented and is very similar to the MATLAB script. We are also working on writing the documentation in Python.