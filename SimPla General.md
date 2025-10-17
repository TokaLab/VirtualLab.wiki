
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

```matlabTextOutput
  Class tokamak
 
  This is the class used to define the machine to be used (new machines
  can be easily added, see documentation and example 4), the scenario 
  (target separatrix), and the methodology to simulate or map kinetic
  profiles on the magnetic surfaces.
 
  Write help tokamak.(properties) to see info about each property
  Write doc toakamk to generate the MATLAB documentation for the
  tokamak class

    Documentation for tokamak
```


its properties:

```matlab
help tokamak.machine
```

```matlabTextOutput
 machine -  Tokamak name
```

```matlab
help tokamak.R0
```

```matlabTextOutput
 R0 -  Major radius of the tokamak
```

```matlab
help tokamak.a
```

```matlabTextOutput
 a -  Minor radius of the tokamak
```

```matlab
help tokamak.wall
```

```matlabTextOutput
 wall -  structure containing wall information
```

```matlab
help tokamak.grid
```

```matlabTextOutput
 grid -  grid of the geometry
```

```matlab
help tokamak.config
```

```matlabTextOutput
 config -  this structure contains various configuration and parameters for equilibrium
```


and methods (functions):

```matlab
help tokamak.machine_upload
```

```matlabTextOutput
  Method machine_upload - tokamak/machine_upload(machine)
 
  machine - it indicates the machine to be uploaded.
  if machine is not used, tokamak/machine_upload(), machine = "Tokalab" is used  
  
  Then, it uploadd the machine specific geometry (major and
  minor radii, grid information, and wall contours).
```

```matlab
help tokamak.scenario_upload
```

```matlabTextOutput
  Method scenario_upload - tokamak/scenario_upload(separatrix, Jt_method)
 
  separatrix - is a number (e.g. 1) which indicates the
  scenario to be used (see Tokalab_Scenario as example)
 
  Jt_method - is a number (e.g.) which defiens the
  functionality between toroidal current and poloidal flux 
  (see Tokalab_Scenario as example)
  
  All this machine and scenario information are stored inside
  tokamak.config
```

```matlab
help tokamak.kinetic_upload
```

```matlabTextOutput
  Method kinetic_upload - tokamak/kinetic_upload()
 
  It uploads the scenario and tokamak specific paramters inside
  the tokamak.config variable.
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

```matlabTextOutput
Tokalab
```


Option 2. 

```matlab
tok = tok.machine_upload();
```

```matlabTextOutput
Tokalab
```


Once machine\_upload is used, some of the properties are uploaded in the class tokamak (tok). You can digit disp(tok) to see the new information. 

```matlab
disp(tok)
```

```matlabTextOutput
  tokamak with properties:

    machine: "Tokalab"
         R0: 6
          a: 2
       wall: [1x1 struct]
       grid: [1x1 struct]
     config: []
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
