In this tutorial we will use a high resolution (fully-resolved) image of the microporous phase to calculate porosity and permeability and feed this information into a lower resolution 3-phase image of a microporous carbonate. 

<img width="527" alt="Screenshot 2024-07-15 at 12 03 20" src="https://github.com/user-attachments/assets/8b7c87e6-4d0c-4854-8739-eb3058f4c0ef">

Fully resolved microporosity of carbonate rock at a resolution of 32nm. 

<img width="486" alt="Screenshot 2024-07-15 at 12 01 04" src="https://github.com/user-attachments/assets/8a7f5961-9c08-412d-a957-ebbb0f68574e">

Micron scale image of carbonate rock at a resolution of 4 microns with solid (white), under-resolved microporosity(grey), and pore (invisible).


1. The first step is to calculate the porosity and permeability of the microporous phase using a high-resolution  image of the microporosity. Navigate to the xpm image directory /xpm/build/Release/bin/images on your system. Here we must first uncompress the images we will use in this tutorial `tar -xf Est_3phase250cubed4micron.raw.tar.gz` and `tar -xf Est_Nano.raw.tar.gz`. We can also view the image characteristics with `cat Est_3phase250cubed4micron.txt` and `cat Est_Nano.txt`. It is very important to note that in both of these images the pores (voids) are labelled with the value 0. The images are also an 8-bit raw format. These are mandatory in all xpm runs and all images must conform to this standard. Furthermore, we note that in the nano image there are only 2 unique values in the image corresponding to the values of pore and solid. In the 3 phase image there are only 3 unique values in the image corresponding to the values of pore, micro, and solid.The image must not contain any other values. 

```
cat Est_3phase250cubed4micron.txt
Size: 250 250 250
res 4 mum
pore=0
solid=2
micropores=1
```
```
cat Est_Nano.txt
Size: 191 191 192
res 0.032 mum
pore=0
solid=1
```

1. Navigate to the xpm directory ` cd [YOUR RELATIVE PATH]/xpm/build/Release/bin/tutorials/tutorial3` on your system. Here you will see a file called config_tutorial3_nano.json. This is the config file we will use for running the first simulation. 

2. Open the config file in your favourite text editor. `vi config_tutorial3_nano.json`. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. The path to the image is relative to the json config file. 
```json
{
  "image": {
    "path" : "../../images/Est_Nano.raw",
    "size" : [191, 191, 192],
    "resolution": 32e-9,
    "phase": {
      "void" : 0, /* void = 0 for pnextract */
      "solid" : 255
    }  
  }, 
```

3. The next section is where we define the solver settings. If we are running the simulation multiple times, we can choose to use the cached values and save the values to use in the future. We also set the decomposition across multiple CPUs. In this example we are using a machine that has 24 CPUs. Make sure that the product of the three numbers equals the number of CPUs on your machine! We also set a convergence tolerance and a maximum number of iterations. 
```json
"solver" : {
    "cache" : { "use" : false, "save" : false },
    "decomposition": [4, 3, 2], /* the product is a number of MPI processes */
    "tolerance" : 1e-9,
    "max_iterations" : 19,
  },
```
4. The last section is where we set the display settings, save settings, and invasion percolation settings. As we are calculating absolute permeability on an image no microporosity we want to display pressure and turn invasion percolation and occupancy images off. Capillary pressure and relative permeability sw step are not used in single phase calculations, but are mandatory in the input file and can be ignored in this case. 
```json
"report" : {
    "display" : "pressure", /* saturation | pressure | permeability | velem | phases */
    "invasion_percolation" : false, /* true */
    "occupancy_images": false,
    "capillary_pressure_sw_step": 0.075, /* 0.05 */
    "relative_permeability_sw_step": 0.05 /* 0.075 */
  }
}
```

5. Save any changes you have made `ESC :wq`

6. Navigate to the location of the xpm executable and run xpm as an administrator with the flag -G to write the output to a file. `./xpm -G [YOUR_RELATIVE_XPM_PATH]/tutorials/tutorial3/config_tutorial3_nano.json`. In this case it will only run PNM extract as there is no microporous phase.

<img width="617" alt="Screenshot 2024-07-15 at 12 14 30" src="https://github.com/user-attachments/assets/ce470e50-f26d-464c-af0a-ab7189a7ff7e">

The pressure rendered in the pore-network run without the -G flag (gui enabled). 

7. Cat the output file to show the calculated porosity and permeability. The results will be displayed for both the inlet and the outlet. We can take the first value of each. 
`cat results\Est_Nano\phi_k_kr_pc.json`

```json
{
  "perm": 0.031538637420419784,
  "poro": 0.32185218843590263
}
```

8. Next we can set up the simulation for the micron scale simulation using these porosity and permeability values for the microporosity. Navigate to the tutorial directory and open the config file in your favourite text editor. `vi config_tutorial3_micro.json`. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. The path to the image is relative to the json config file.
```json
{
  "image": {
    "path" : "../../images/Est_3phase250cubed4micron.raw",
    "size" : [250, 250, 250],
    "resolution": 4e-6,
    "phase": {
      "void" : 0, /* void = 0 for pnextract */
      "solid" : 2
    }  
  },
```
9. Next we define the Darcy elements based on the nano-scale results file. 
```json
  "darcy": [
    /* poro (fraction)
     * perm (mD)
     */
    { "value": 1, "file": "../../results/Est_Nano/phi_k_kr_pc.json" 
	}
```
10. The solver and report sections remain the same as the nano simulation. 

```json
 "solver" : {
    "cache" : { "use" : false, "save" : false },
    "decomposition": [4, 3, 2], /* the product is a number of MPI processes */
    "tolerance" : 1e-9,
    "max_iterations" : 19
  },
  "report" : {
    "display" : "pressure", /* saturation | pressure | permeability | velem | phases */
    "invasion_percolation" : false, /* true */
    "occupancy_images": false,
    "capillary_pressure_sw_step": 0.075, /* 0.05 */
    "relative_permeability_sw_step": 0.05 /* 0.075 */
  }
}
```

11. Save the output `ESC + :wq` and run xpm from the xpm base directory `./xpm [YOUR_RELATIVE_XPM_PATH]/tutorials/tutorial3/config_tutorial3_micro.json`. xpm will then extract the macro network using PNM extract and then compute the total poro and perm using xpm.

```
=========== pnextract end ===========

network
  nodes: 1,539
  throats: 1,250
  (connected)
  isolated 1366 nodes
  inlet perm: 0.217310 mD
  outlet perm: 0.217310 mD
  residual: 6.506e-10, iterations: 15

image
  total: 15,625,000
  void:  1,283,635
  solid: 4,498,372
  darcy: 9,842,993
  total porosity: 28.94%

connectivity (isolated components)... done
  eff. porosity: 28.84%
  macro: 1,536
  darcy: 9,824,793

matrix
  decompose 24 (4, 3, 2) procs... done
  input build... done
  input store [892 MB]... done
  solve hypre MPI... done 23s
  inlet perm: 0.316173 mD
  outlet perm: 0.315826 mD
  residual: 2.528e-09, iterations: 19

3D faces... done 0s
```
You should see something like this for the visualisation:

<img width="674" alt="Screenshot 2024-07-15 at 12 24 26" src="https://github.com/user-attachments/assets/a02e4bc2-957d-4719-8a19-8383399096f5">



As we are not running a multiphase simulation, the Pc and Kr curves will be blank.
