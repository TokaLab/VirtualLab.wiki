
# SimPla \- Simulated Plasma

SimPla, or Simulated Plasma, is a TokaLab module used to simulate a plasma in a tokamak geometry by imposing a target separatrix (fixed boundary). SimPla has been developed for educational purposes and therefore it is based on the simplest (and less efficient) numerical approaches. 


The module implements a Grad\-Shafranov solver aiming at minimising the error on the Grad\-Shafranov equation and by imposing constant poloidal flux $\psi \;$ (*psi*) on the target separatrix.


The module contains three main classes: **tokamak**, **geometry** and **equilibrium**. 


The class **tokamak** aims at uploading the machine (standard is TokaLab), the scenario (standard is Single Null, SN), and the methodology for the kinetic profile simulation (at the moment, only analytic radial basis functions are implemented).  


The class **geometry** takes as input the class tokamak and generates the grid (standard is 70 x 80), the wall contours, and other utilities used later. 


The class **equilibrium** takes as input the class tokamak and geometry, generates the target separatrix given the scenario and solves the Grad\-Shafranov equation by imposing constant flux on the target separatrix. Then, critical points (O and X points) are found together with the Last Closed Flux Surface (LCFS) and the normalised poloidal flux $\psi_n$ (*psi\_n*) is evaluated. Therefore, the kinetic and F profiles are calculated. 

# Class *tokamak*

The class tokamak is used to define the machine to be used and the (standard) scenario to upload. New machines and geometries are expected to be implemented inside this script, by allowing the rest of the pipeline (geometry and equilibrium) machine independent. 


The class tokamak contains six properties and three main methods. 


 **Properties:** 

-  *machine* 
-  *R0* 
-  *a* 
-  *wall* 
-  *grid* 
-  *config* 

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
tok = tokamak;
```

By pressing disp(tok) in your command window you will see that tok now contains the properties, but they are empty. Therefore, you need to upload you machine. If you are using TokaLab standard geometry, you have two options: 


Option 1. 

```matlab
tok = tok.machine_upload("Tokalab");
```

Option 2. 

```matlab
tok = tok.machine_upload();
```

Once machine\_upload is used, some of the properties are uploaded in the class tokamak (tok). You can digit disp(tok) to see the new information. 

```matlab
disp(tok)
```

Then, you have to upload the scenario, which takes as input the variable separatrix and Jt\_method. Both are expected to be integers numbers (1, 2, etc.) and each number defines a separatrix and how the toroidal current is mapped as a function of the poloidal flux.   

```matlab
tok = tok.scenario_upload(1,1);
```

Then, the *kinetic\_upload* function should be used to update kinetic profile relative information. Analogously to *scenario\_upload*, *kinetic\_upload* is though to take a numeric input (*kinetic*) which defines one standard configuration. 


However, at the moment, only one configuration is implemented and therefore you have just to run the empty one. 

```matlab
tok = tok.kinetic_upload();
```
# Class *geometry*

This class allows to prepare the computational geometry for SimPla (and other module dependent on SimPla, like SynDiag). This class is machine independent since takes the input from the class **tokamak**.


The class **geometry** contains six properties and three main methods. 


 **Properties:** 

-  *R0* 
-  *a* 
-  *R* 
-  *Z* 
-  *dR* 
-  *dZ* 
-  *grid* 
-  *wall* 

 **Functions:** 

-  *import\_geometry(tokamak)* 
-  *build\_geometry( )* 
-  *inside\_wall( )* 
-  *geo\_operator* 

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

# Class *equilibrium*
